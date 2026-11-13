---
id: ps-ap05
title: Cache Anahtarı ve Normalleştirme Karşılaştırma Düzeneği
tur: uygulama
seviye: orta
on_kosullar:
- PF02
- PF04
- PF10
kaynaklar:
- https://portswigger.net/web-security/web-cache-poisoning
- https://portswigger.net/web-security/web-cache-deception
- https://www.rfc-editor.org/rfc/rfc9111.html
- https://docs.python.org/3.14/library/urllib.parse.html
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF02](../temeller/ps-pf02.md), [PF04](../temeller/ps-pf04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı  

# Cache Anahtarı ve Normalleştirme Karşılaştırma Düzeneği

## Öğrenme hedefi ve kurulum

Cache anahtarının aynı olması, iki isteğe aynı yanıtı vermenin doğru olduğunu iddia eder. Bu uygulamada bu iddiayı doğrudan sınayacağız: bir isteğin soğuk origin yanıtını, başka bir isteğin ısıttığı cache üzerinden alınan yanıtla karşılaştıracağız. Hatalı ve düzeltilmiş model aynı origin fonksiyonunu kullanır; sonuç farkı uygulama verisini değiştirerek üretilmez.

Python 3.14.8 ve standart kütüphane yeterlidir. Ağ bağlantısı, HTTP sunucusu, CDN hesabı, credential ve dosyaya veri yazan runtime yoktur. Ece ve Can iki sabit test aktörüdür. Onlara ait `PROFILE-ECE` ve `PROFILE-CAN` metinleri sentetik işaretleyicidir; kişisel veri değildir. Bu yerel bellek modeli gerçek CDN veya Academy labı çalıştırıldığını göstermez.

Ön koşullar PF02, PF04 ve PF10. Kavramların mevcut ayrıntılı anlatımı API Cache Güvenliği (bu derleme dışında) ve Web Cache CDN ve Host Tabanlı Güvenlik (bu derleme dışında). Bu not onların üzerine çalıştırılabilir bir karşılaştırma düzeneği ekler.

## Kaynak ile özgün model arasındaki sınır

[Academy cache poisoning](https://portswigger.net/web-security/web-cache-poisoning#how-does-a-web-cache-work), yanıtı etkileyen girdiler ile cache eşdeğerliğinin ilişkisini açıklar. [Cache deception](https://portswigger.net/web-security/web-cache-deception#cache-rules), origin ile saklama kurallarının farklı yorumunu öğretir. Buradaki route'lar, query sözleşmesi, aktörler, test dizileri ve düzeltme kullanıcı için yazılmış özgün örnektir; resmî lab çözümü değildir.

[RFC 9111 `2–4](https://www.rfc-editor.org/rfc/rfc9111.html#section-2), saklama ile yeniden kullanmanın farklı kararlar olduğunu; method/URI ve temsil varyantlarının dikkate alınmasını açıklar. `5.2'de `no-cache` yeniden doğrulama koşulu, `no-store` saklamama, niteliksiz `private` ortak cache'e koymama anlamındadır. Bu model tam RFC uygulamaz: HTTP Age hesabı, Vary parser'ı, validator/304, freshness heuristics, koşullu istekler ve ağ gecikmesi yoktur.

[Python URL parsing security](https://docs.python.org/3.14/library/urllib.parse.html#url-parsing-security), parser'ın güvenlik doğrulamasının yerini almadığını belirtir. Model bu nedenle bütçe, origin-form, karakter ve query sözleşmesini açıkça denetler. `unquote(errors="strict")` geçersiz UTF-8'i reddeder; percent üçlüsünün biçimi ayrıca kontrol edilir. Kaynakların yalnız belirtilen bölümleri okundu; bütün RFC veya bütün Academy ailesi tamamlandı sayılmadı.

## Normal origin sözleşmesi

| Girdi | Origin'in kararı |
|---|---|
| `/catalog` | Varsayılan Türkçe KATALOG; public |
| `/catalog?lang=en` | İngilizce CATALOG; public |
| Tekrarlı lang | İlk lang değeri geçerli |
| `/assets/logo.txt` | Aktörden bağımsız LOGO; public |
| `/profile` ve alt yolları | Çağıran aktörün PROFILE işaretleyicisi; private, no-store |
| Başka yol | 404 NOT_FOUND; no-store |

Yol bir kez percent decode edilir, sonra boş/dot segmentleri kaldırılır. `/assets/./logo.txt` ve `/%61ssets/logo.txt` bu küçük uygulamada aynı route'a gider. `/%2570rofile` tek decode sonunda `/%70rofile` olur; ikinci kez decode edilmediği için profil route'u değildir. Bu özel sözleşme bütün web sunucularına atfedilmez.

Query'de yalnız lang=tr/en, en fazla altı alan kabul edilir. İlk değeri kullanmak modelin açık seçimidir; evrensel query standardı değildir. Gerçek sistem tekrarlı parametreyi reddedebilir, sonuncuyu seçebilir veya liste olarak işleyebilir. Cache sözleşmesi seçilen davranışla uyumlu olmalıdır.

## Deney A — Normalleştirme bilgi kaybettirirse

Soğuk başlangıçta `/catalog?lang=tr&lang=en` KATALOG, ters sıra CATALOG üretir. Hatalı cache anahtarı çiftleri alfabetik sıralar; iki farklı sıra aynı key olur. İlk isteğin ardından ikinci istek HIT alır ve KATALOG görür. Normal origin'in CATALOG üretmesi gerektiği için yanıt karışması somuttur.

Burada dil karışması gösterildi; XSS, hesap ele geçirme veya hassas veri sızıntısı gösterilmedi. Zararsız bir içerik farkı, daha ağır bir etkiye kendiliğinden yükseltilmez. Düzeltmede origin ve cache aynı ayrıştırılmış `Parsed` nesnesini kullanır; catalog key'ine etkin dil girer. Etkisiz ikinci lang alanını key'e almamak bu kapalı modelde doğrudur, çünkü başka hiçbir kod onu kullanmaz.

## Deney B — Dosya uzantısı saklama yetkisi vermez

Model origin'i `/profile/theme.css` yolunu profil alt yolu kabul eder. Hatalı cache ise ham yol .css ile bittiğinde public sayar ve yanıtın `private, no-store` direktifini yok sayar. Ece'nin ilk isteği MISS olarak kendi marker'ını üretir; aynı yolu Can istediğinde HIT ile Ece marker'ı döner. Ters aktör sırası da aynı kusuru gösterir.

İki koşul birlikte gereklidir: origin kişiselleştirilmiş yanıt üretmeli ve ortak katman bu yanıtı yanlışlıkla saklayıp başka aktöre vermelidir. Yanıtın kendi başlığında no-store bulunması, hatalı modelin buna uyduğunu ispatlamaz. Yalnız .css uzantısı veya tek bir HIT gözlemi de sızıntı kanıtı değildir.

Düzeltilmiş model route sınıfını aynı ayrıştırılmış veriden seçer; profile için hem cache lookup hem store devre dışıdır. İkinci istek origin'e gider, Can kendi marker'ını alır. Kişisel içeriğe yalnız bir kullanıcı adı ekleyerek cache key üretme yolu seçilmedi; bu model kişisel veriyi ortak cache'ten çıkarır.

## Çalıştır ve gerçek çıktıyı yorumla

Her çalışma dizininden fish uyumlu komutlar:

> **Yayın dışında bırakılan kaynak bloğu:** Bu 2 satırlık yerel kaynak/çalıştırma/test bloğu kişisel çalışma dizinlerine bağlıydı. Yalnız yol metni değil, bloğun tamamı çıkarıldı. Ayrı proje ve test kaynakları bu sürümde dağıtılmıyor; bu bölüm tek başına çalıştırılabilir bir paket değildir.

İlk komut query_order, private_suffix ve same_public için weak/aligned karşılaştırmasını JSON olarak verir. `hit` önceki kaydın kullanılması, `stored` bu çağrıda yeni kayıt yazılmasıdır. `age` yalnız sentetik saat farkıdır; HTTP Age header'ı değildir. `origin_calls` origin'in gerçekten kaç kez çağrıldığını sayar.

2026-10-30 yerel çalışmasında query_order/weak ikinci yanıtı KATALOG, aligned ikinci yanıtı CATALOG oldu. private_suffix/weak ikinci yanıtı PROFILE-ECE; aligned ikinci yanıtı PROFILE-CAN oldu. same_public/aligned ikinci çağrı HIT, origin_calls=1 verdi. Dolayısıyla düzeltme public cache kullanımını korurken ayrılması gereken yanıtları ayırıyor.

## Kontroller ve yeniden test

**15 davranış testi geçti.** Pozitif baseline'lar, iki aktör sırası, query sıra çakışması, tek decode, bozuk girdi, exact TTL sınırı, saat geri gidişi, temizleme ve kayıt bütçesi denetlendi. Ayrıca dokuz hedef × iki aktörden oluşan 18 isteğin bütün sıralı çiftleri, yani 324 ısıtma/okuma durumu karşılaştırıldı. Düzeltilmiş modelin her ikinci yanıtı cache'siz origin oracle'ıyla eşleşti.

Bu oracle güvenlik sözleşmesinin tamamını dışarıdan doğrulamaz: cache ile aynı origin fonksiyonuna dayanır. Origin'in aktör marker'ı ve dil davranışı ayrıca sabit beklentilerle test edildi. Hatalı modelin bozulduğunu doğrulayan karşı örnekler, testin yanlışlıkla her iki modeli de başarılı saymasını önler. Hatalı modele bilinçli düzeltme yapılırsa karşı örnek testlerinin beklentisi de yeniden değerlendirilir.

Cache beş zaman birimi sonra kaydı yeniden kullanmaz; zaman geriye gidemez. En fazla 16 kayıt saklanır; kapasite dolunca ilk eklenen çıkarılır. Bu FIFO davranışıdır, LRU değildir. TTL testi gerçek zaman uyumaz. Saklanmış eski kayıtların ömrü ile yeni politika ayrı konulardır: gerçek dağıtımda eski hatalı kayıtların temizlenmesi ayrıca doğrulanmalıdır. Yerel `clear()` yalnız bu nesnenin kayıtlarını siler.

## Bağımsız teknik inceleme

2026-10-30 tarihinde bağımsız inceleyici, model kodunu değiştirmeden ikinci bir kontrol yaptı. Kendi oracle'ı origin() veya parse_target() çağırmadı; dokuz hedefin sabit beklenen status/body/cache-control tablosunu kullandı. 324/324 ısıtma/okuma çifti geçti; iki weak karşı örnek ayrıca yeniden üretildi. Bu sayı yalnız dokuz hedef × iki aktörün t0/t1 çiftleridir; bütün query/path girdileri, uzun istek dizileri veya TTL kombinasyonları değildir. Somut P1/P2 bulgu kaydedilmedi. İnceleme kaydı (yerel dosya; yayın dışında) önceki not sürümünün ve aynı kalan kodun hash'lerini tarihsel olarak korur.

## Teşhis ve sınırlar

Farklı sonuç görürsen önce komutu temiz bir süreçte çalıştır, aynı model nesnesi ve zaman sırasını kontrol et. `ValueError` bir güvenlik bulgusu değildir; modelin desteklemediği girdi veya bütçe aşımı olabilir. Hatalı Unicode, host içeren URL, fragment, backslash, root üstüne çıkan path veya tanınmayan aktör açıkça reddedilir. Bu reddetmelerden gerçek bir proxy'nin davranışı çıkarılamaz.

Ağ, TLS, gerçek HTTP başlık parser'ı, browser cache, CDN edge seçimi, authentication, çok süreçli tutarlılık ve invalidation dağıtımı sınanmadı. Modelde aktör çağıran kodun verdiği güvenilir fixture'dır. `aligned` ayarı süreç kurulumu sırasında güvenilir kod tarafından seçilir; uzaktan değiştirilen güvenlik kontrolü değildir. Gerçek hedefe taşıma, ayrı scope ve ürün yapılandırması kanıtı gerektirir.

Burp bu ağsız uygulamanın ön koşulu değildir. Yetkili ayrı bir HTTP labında karşılıkları Repeater ile kontrollü sıra, Comparer ile semantik body farkı, Logger ile gerçekten gönderilen girdiyi incelemektir. Bu çalışmada bu araçlardan gerçek trafik kaydı alınmadı.

## Alıştırmalar

1. Hatalı query modeli aynı dili ilk sıraya koyan iki istekte neden kusuru göstermeyebilir?
2. Public LOGO'nun iki aktöre aynı dönmesi neden beklenen davranıştır?
3. Suffix kuralını kaldırıp private yanıtta lookup'u açık bırakmak eski cache kayıtları varken yeterli midir?
4. Origin ikinci lang değerini log dışında bir iş kararında kullanmaya başlarsa mevcut aligned key hâlâ yeterli midir?

> **Success:** Açıklamalı çözümler
> 1. Origin sonuçları da aynıysa cache eşdeğerliği çelişmez; karşılaştırmanın farklı baseline'lara ihtiyacı vardır.
> 2. Kaynak aktörden bağımsızdır ve public sözleşmesi bunu açıklar. HIT tek başına açık değildir.
> 3. Hayır. Yeni store engellense de eski kayıt hit olabilir. Politika ve purge birlikte ele alınır.
> 4. Hayır. Yanıtı etkileyen yeni boyut anahtar sözleşmesine girmeli veya bu istekler cache dışı kalmalıdır.

## Tam model kaynağı


```python
"""Ağsız, sabit route'lu cache/origin eşdeğerliği modeli; HTTP cache değildir."""
from dataclasses import dataclass, asdict
from urllib.parse import unquote, parse_qsl
import json
import re

@dataclass(frozen=True)
class Parsed:
    raw_path: str
    path: str
    pairs: tuple[tuple[str, str], ...]
    language: str

@dataclass(frozen=True)
class Response:
    status: int
    body: str
    cache_control: str

@dataclass(frozen=True)
class Observation:
    response: Response
    hit: bool
    stored: bool
    age: int
    key: tuple
    origin_calls: int

def parse_target(target: str) -> Parsed:
    if not isinstance(target,str) or not 1 <= len(target) <= 256:
        raise ValueError('Hedef metin 1..256 karakter olmalı')
    if any(ord(c)<33 or ord(c)>126 for c in target) or '#' in target or '\\' in target:
        raise ValueError('Yalnız ASCII origin-form; boşluk/fragment/backslash yok')
    if not target.startswith('/') or target.startswith('//'):
        raise ValueError('Şema veya authority kabul edilmez')
    if re.search(r'%(?![0-9A-Fa-f]{2})',target):
        raise ValueError('Hatalı percent üçlüsü')
    raw_path,_,query=target.partition('?')
    path=unquote(raw_path,errors='strict')
    if any(ord(c)<33 or ord(c)>126 for c in path) or any(c in path for c in '\\?#'):
        raise ValueError('Çözülmüş path desteklenmiyor')
    # Bu modelin normalizasyon sözleşmesi: tek decode, sonra dot segmentleri.
    segments=[]
    for part in path.split('/'):
        if part in ('','.'):continue
        if part=='..':
            if not segments:raise ValueError('Model kökünün üstü')
            segments.pop()
        else:segments.append(part)
    pairs=tuple(parse_qsl(query,keep_blank_values=True,strict_parsing=True,
                          errors='strict',max_num_fields=6))
    if any(k!='lang' or v not in ('tr','en') for k,v in pairs):
        raise ValueError('Yalnız lang=tr veya lang=en desteklenir')
    return Parsed(raw_path,'/'+'/'.join(segments),pairs,pairs[0][1] if pairs else 'tr')

def route(path: str) -> str:
    if path=='/catalog':return 'catalog'
    if path=='/assets/logo.txt':return 'logo'
    if path=='/profile' or path.startswith('/profile/'):return 'profile'
    return 'missing'

def origin(parsed: Parsed, actor: str) -> Response:
    if actor not in ('ece','can'):raise ValueError('Sentetik aktör bilinmiyor')
    selected=route(parsed.path)
    if selected=='catalog':return Response(200, 'KATALOG' if parsed.language=='tr' else 'CATALOG','public, max-age=5')
    if selected=='logo':return Response(200,'LOGO','public, max-age=5')
    if selected=='profile':return Response(200,'PROFILE-'+actor.upper(),'private, no-store')
    return Response(404,'NOT_FOUND','no-store')

class Cache:
    """Sabit 5 zaman birimi TTL, 16 FIFO kayıt; tek süreç, eşzamanlılık yok."""
    def __init__(self, *, aligned: bool):
        if type(aligned) is not bool:raise ValueError('aligned bool olmalı')
        self.aligned=aligned
        self._entries={}
        self._now=-1
        self.origin_calls=0

    def clear(self):
        self._entries.clear()

    @property
    def size(self):return len(self._entries)

    def get(self,target: str,actor: str,*,now: int) -> Observation:
        parsed=parse_target(target)
        if actor not in ('ece','can'):raise ValueError('Sentetik aktör bilinmiyor')
        if type(now) is not int or now<0 or now<self._now:
            raise ValueError('Zaman negatif veya geriye doğru olamaz')
        selected=route(parsed.path)
        if self.aligned:
            # Aynı ayrıştırılmış temsili origin ve cache birlikte kullanır.
            key=('GET',selected,parsed.language if selected=='catalog' else '')
            eligible=selected in ('catalog','logo')
        else:
            # Kasıtlı iki kusur: sıra önemli query'yi sırala; suffix'i public say.
            key=('GET',parsed.path,tuple(sorted(parsed.pairs)))
            eligible=selected in ('catalog','logo') or parsed.raw_path.endswith('.css')
        self._now=now
        item=self._entries.get(key) if eligible else None
        if item and now-item[0]<5:
            return Observation(item[1],True,False,now-item[0],key,self.origin_calls)
        if item:del self._entries[key]
        self.origin_calls+=1
        response=origin(parsed,actor)
        store=eligible and response.status==200
        if self.aligned:store=store and response.cache_control=='public, max-age=5'
        if store:
            if len(self._entries)>=16:self._entries.pop(next(iter(self._entries)))
            self._entries[key]=(now,response)
        return Observation(response,False,store,0,key,self.origin_calls)

def demo():
    result={}
    scenarios={
      'query_order':[('/catalog?lang=tr&lang=en','ece'),('/catalog?lang=en&lang=tr','can')],
      'private_suffix':[('/profile/theme.css','ece'),('/profile/theme.css','can')],
      'same_public':[('/assets/./logo.txt','ece'),('/assets/logo.txt','can')],
    }
    for name,requests in scenarios.items():
        result[name]={}
        for aligned in (False,True):
            cache=Cache(aligned=aligned)
            result[name]['aligned' if aligned else 'weak']=[asdict(cache.get(t,a,now=i)) for i,(t,a) in enumerate(requests)]
    return result

if __name__=='__main__':print(json.dumps(demo(),ensure_ascii=False,indent=2))
```

Testler: test_cache_model.py (yerel dosya; yayın dışında).

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/web-cache-poisoning)
- [portswigger.net](https://portswigger.net/web-security/web-cache-deception)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9111.html)
- [docs.python.org](https://docs.python.org/3.14/library/urllib.parse.html)
