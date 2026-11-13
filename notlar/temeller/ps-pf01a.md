---
id: ps-pf01a
title: Form JSON XML ve Multipart Gövdelerini Karşılaştırmak
tur: ders
seviye: başlangıç
on_kosullar:
- PF01
- PF02
kaynaklar:
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/POST
- https://www.rfc-editor.org/rfc/rfc8259.html
- https://www.w3.org/TR/xml/
- https://www.rfc-editor.org/rfc/rfc7578.html
- https://docs.python.org/3.14/library/xml.etree.elementtree.html
- https://docs.python.org/3.14/library/email.parser.html
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı; 10 sınırlı üretici/round-trip
  testi
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](ps-pf01.md), [PF02](ps-pf02.md)

**Seviye:** başlangıç  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı; 10 sınırlı üretici/round-trip testi  

# Form JSON XML ve Multipart Gövdelerini Karşılaştırmak

## Hedef ve aynı kaydın dört temsili

HTTP framing, gövdenin nerede başlayıp bittiğini söyler; Content-Type ise bulunan baytların hangi biçimde yorumlanacağını bildirir. Bu dersi PF01 ve PF02'den sonra oku. Sorgu parametresi, form alanı, JSON üyesi ve multipart parçasını tek bir “parametre” sözcüğüyle belirsizleştirmeden ayırabilmelisin.

Özgün kaydımızın title değeri `Mavi & Yeşil`, count değeri 2, tags listesi a ve b'dir. Aynı veriyi dört üreticiyle yazdık; multipart ayrıca beş baytlık `NOTE\n` dosya parçası taşır. Bu yüzden multipart ile diğer üç gövde tamamen aynı bayt içeriğinin alternatifleri değildir; ortak iş alanları eşdeğer, dosya eki ek veridir. Ağ ve dosya upload işlemi yapılmadı.

| Temsil | Content-Type | Yerelde ölçülen gövde baytı | Tipik yapı |
|---|---|---:|---|
| Form | application/x-www-form-urlencoded | 45 | Tekrarlanabilen ad/değer çiftleri |
| JSON | application/json | 52 | Nesne, sayı, dizi ve metin |
| XML | application/xml | 128 | Eleman, metin ve ağaç |
| Multipart | multipart/form-data; boundary=ps-pf01a-fixture | 605 | Başlık ve içerik taşıyan ayrı parçalar |

Bu sayılar yalnız ekli üreticinin sabit girdisi içindir. Boşluk, declaration, charset, boundary veya dosya içeriği değişince değişir. Content-Length karakter sayısı değildir; üretici `len(body_bytes)` kullanır. Yerel Python 3.14.8 ile on test geçti.

## Form — Ayırıcı ile değerin içindeki karakter

~~~text
title=Mavi+%26+Ye%C5%9Fil&count=2&tag=a&tag=b
~~~

Burada dış `&` çiftleri ayırır; `%26` title değerindeki ampersand'ı temsil eder. `+` boşluk olarak yorumlanır. `%C5%9F` UTF-8 baytlarından ş karakterine dönüşür. Form çözümleme sonrası count, `"2"` metnidir; iş katmanı sayı istiyorsa ayrıca tür dönüşümü ve aralık kontrolü yapar. `tag` iki kez geldiği için sırayı/çokluğu erken sözlüğe çevirerek kaybetme.

[MDN POST](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/POST#url-encoded_form_submission), form gövdesinin çiftler üzerinden kodlandığını açıklar. Aynı görünür ad/değer yapısı URL query'de de bulunabilir; ama query request-target'tadır, bu örnekteki form body'dedir. Uygulama iki kaynağı birleştiriyorsa “body mi query mi öncelikli?” ayrı sözleşmedir.

## JSON — Tür bilgisi ve nesne üyesi

~~~json
{"title":"Mavi & Yeşil","count":2,"tags":["a","b"]}
~~~

JSON'da ampersand alan ayırıcı değildir; string verisidir. Count tırnaksız sayıdır, tags dizidir. Bir JSON string içindeki `%26` JSON parser'ıyla kendiliğinden ampersand'a dönmez. `null`, alanın hiç bulunmaması, boş metin ve sıfır aynı iş anlamına gelmeyebilir. Şema bu farkı açıkça seçmelidir.

[RFC 8259 `4](https://www.rfc-editor.org/rfc/rfc8259.html#section-4), nesne adlarının tekil olmasını birlikte çalışabilirlik için önerir; yinelenen adlarda uygulamalar farklı davranabilir. Bu ders tekrarlı JSON anahtarının hangi değeri kazanacağını evrensel kural ilan etmez. PF07B'nin dar JSON modeli duplicate alanı reddeder; bu bir uygulama sözleşmesidir. Sayı görünümü de otomatik olarak iş kuralı değildir: count=2 ile count=-2 sözdizimsel açıdan sayı olabilir, ikincisinin izinli olup olmadığı domain kararıdır.

## XML — Metin ve markup ayrımı

~~~xml
<record><title>Mavi &amp; Yeşil</title><count>2</count><tag>a</tag><tag>b</tag></record>
~~~

Görsel parça, üreticinin XML declaration satırını göstermiyor; yukarıdaki 128 bayt declaration dahil gerçek çıktıya aittir. XML parser'ından sonra title metni `Mavi & Yeşil` olur. Count elemanının metni `"2"`'dir; bu örnekte XSD tür ataması yoktur. İki tag iki ayrı düğümdür. JSON dizisini XML'de nasıl modelleyeceğini API sözleşmesi belirler.

[XML 1.0 `2.4](https://www.w3.org/TR/xml/#syntax), markup ile karakter verisini ayırır; metindeki < ve & uygun temsil ister. Yerel üretici title'ı XML ağacında text olarak atar. `<b>mavi</b> & atlas` başlığı yeni b düğümü oluşturmaz; aynı metin geri okunur. String birleştirerek XML kurmakla ağaç API'sine metin vermek bu nedenle aynı işlem değildir.

[ElementTree](https://docs.python.org/3.14/library/xml.etree.elementtree.html) örneğimiz yalnız kendi ürettiği küçük XML'i geri okur. Dış XML, DTD/entity, büyük ağaç, schema validation, imza veya XXE testi yoktur. Basit round-trip sonucu güvenilmeyen XML'i işleyen bir servisin güvenli olduğunu kanıtlamaz.

## Multipart — Dış gövde ve iç parçalar

Content-Type'taki boundary parametresi `ps-pf01a-fixture` iken gövdedeki ayraç `--ps-pf01a-fixture` olarak başlar. Son ayraçta ayrıca kapanış `--` bulunur. Parçalar CRLF ile yazılır. Kısaltılmış iki parçalı görünüm:

~~~text
--ps-pf01a-fixture
Content-Disposition: form-data; name="title"
Content-Type: text/plain; charset=utf-8

Mavi & Yeşil
--ps-pf01a-fixture
Content-Disposition: form-data; name="attachment"; filename="note.txt"
Content-Type: text/plain

NOTE
--ps-pf01a-fixture--
~~~

Bu görünümde count ve iki tag parçası çıkarılmıştır; **605 baytın tamamı değildir**. Kopyalayıp 605 uzunluğuyla göndermek tutarsız olur. Gerçek üretici beş parça oluşturur; test bunların alan adını, tekrarını, iç baytlarını ve kapanışını denetler.

[RFC 7578 `4](https://www.rfc-editor.org/rfc/rfc7578.html#section-4), boundary ve her parçadaki form-data/name bilgisini tanımlar. Filename, depolama yolu olarak körlemesine kullanılmaz. Bir parçada Content-Type: text/plain yazması, dosya içeriğinin gerçekten güvenli olduğunun kanıtı değildir. Toplam HTTP Content-Length bütün multipart gövdesini sayar; yalnız dosyanın dört baytını saymaz.

Üretici sabit boundary kullanır ve veriyle çakışırsa reddeder. Bu üretim upload sistemi için genel sınır seçme algoritması değildir. Testte [BytesParser](https://docs.python.org/3.14/library/email.parser.html) MIME yapısını okumak için açık policy ile kullanılır; e-posta parser'ının toleransı HTTP upload güvenlik doğrulayıcısı olarak önerilmez.

## Parser seçimi ve yanlış pozitif

Content-Type'ı form'dan JSON'a değiştirmek gövdeyi JSON'a dönüştürmez. Yerel testte form baytları JSON parser'ına verildiğinde parse hatası oluşur. Bir gerçek servisin 400/415 döndürmesi bu durumda beklenen kontrat olabilir; güvenlik açığı değildir. Buna karşılık bir katman JSON diye doğrularken başka katman farklı biçimde işliyorsa temsil ayrışması ayrıca incelenir. Ayrışma gözlemi de tek başına yetki veya veri/kod ihlali değildir.

Burp Inspector'ın gösterdiği çözülmüş değerle Raw body'yi birlikte oku. Content-Type parametreleri, tekrar eden alanlar ve charset dönüşümü gözlem kaydının parçasıdır. Otomatik Content-Length düzeltmesi mesaj tutarlılığına yardım eder; body'nin iş anlamını doğrulamaz. Bu ders Burp üzerinden istek göndermedi.

## XML karakter sınırında bağımsız inceleme

İlk sürüm U+FFFE ve U+FFFF değerlerini kabul ediyor, fakat üretilen XML yeniden ayrıştırılamıyordu. Bağımsız inceleme bu iki küçük karşı örneği gösterdi. [XML 1.0 karakter üretimi](https://www.w3.org/TR/xml/#charsets) bu iki kod noktasını dışlar. Üretici şimdi ikisini reddeder; U+FFFD ve U+10FFFF için pozitif round-trip kontrolü korunur. Bütün noncharacter değerlerini tek kalemde reddetmek yerine seçilen XML 1.0 sözleşmesini izleriz. Üreticinin diğer başlık sınırları uygulama tercihidir; bütün XML karakterlerinin kabul edildiği iddia edilmez.

## Çalıştırma ve test sınırı

> **Yayın dışında bırakılan kaynak bloğu:** Bu 2 satırlık yerel kaynak/çalıştırma/test bloğu kişisel çalışma dizinlerine bağlıydı. Yalnız yol metni değil, bloğun tamamı çıkarıldı. Ayrı proje ve test kaynakları bu sürümde dağıtılmıyor; bu bölüm tek başına çalıştırılabilir bir paket değildir.

Komutlar stdout'a JSON veya test raporu yazar. Üçüncü taraf paket, network, credential, socket ve runtime dosya yazımı yoktur. Başlık 1–80 karakter, count 0–10 tam sayı, tags 1–4 kısa etiketle sınırlıdır. Bool değer sayı yerine kabul edilmez; kontrol/surrogate, XML 1.0 dışında kalan U+FFFE/U+FFFF ve boundary çakışması reddedilir. Testler yalnız bu sınırlı üreticinin çıktısını denetler; genel parser fuzzing veya gerçek browser form gönderimi yapılmadı.

## Alıştırmalar

1. Count'u 2 yerine "2" yapmak hangi temsilde açık tür değiştirir?
2. Multipart ekinin filename alanı neden sunucudaki dosya yolu sayılmaz?
3. XML başlığına literal <b> koyup b elementi görmüyorsan bu bir hata mı?
4. Form'da iki tag varken JSON'da tek tag üyesini iki kez kullanmak aynı sözleşme midir?

> **Success:** Cevaplar
> 1. JSON'da sayı metne dönüşür. Form/XML örneğinde sayı zaten metinden domain tipine çevrilir.
> 2. Bu istemcinin metadata beyanıdır; uygulama güvenli depolama kimliğini ayrıca seçer.
> 3. Text olarak atanan veri markup'a dönüşmemelidir; beklenen davranıştır.
> 4. Hayır. JSON'da açık dizi çokluğu temsil eder; yinelenen nesne anahtarlarının işlenmesi belirsiz olabilir.

## Kaynak kodu


```python
"""Dört sabit gövde temsili; ağsız üretici, genel upload/XML parser'ı değil."""
from dataclasses import dataclass
from urllib.parse import urlencode
import json
import re
import xml.etree.ElementTree as ET

BOUNDARY='ps-pf01a-fixture'
@dataclass(frozen=True)
class Body:
    content_type: str
    data: bytes
    @property
    def content_length(self):return len(self.data)


def bodies(title='Mavi & Yeşil',count=2,tags=('a','b')):
    if not isinstance(title,str) or not 1<=len(title)<=80:
        raise ValueError('Başlık 1..80 karakter olmalı')
    if any(ord(c)<32 or ord(c)==127 or 0xD800<=ord(c)<=0xDFFF or ord(c) in (0xFFFE,0xFFFF) for c in title):
        raise ValueError('Başlıkta kontrol, surrogate veya XML dışı kod noktası olamaz')
    if type(count) is not int or not 0<=count<=10:
        raise ValueError('count 0..10 tam sayı olmalı')
    if not isinstance(tags,tuple) or not 1<=len(tags)<=4 or any(not isinstance(t,str) or not re.fullmatch('[a-z]{1,8}',t) for t in tags):
        raise ValueError('1..4 kısa küçük harf tag gerekli')
    pairs=[('title',title),('count',str(count)),*[('tag',t) for t in tags]]
    form=urlencode(pairs).encode('ascii')
    data=json.dumps({'title':title,'count':count,'tags':list(tags)},ensure_ascii=False,separators=(',',':')).encode('utf-8')
    root=ET.Element('record');ET.SubElement(root,'title').text=title
    ET.SubElement(root,'count').text=str(count)
    for t in tags:ET.SubElement(root,'tag').text=t
    xml=ET.tostring(root,encoding='utf-8',xml_declaration=True)
    multipart=[]
    for name,value in pairs:
        raw=value.encode('utf-8')
        if ('--'+BOUNDARY).encode() in raw:raise ValueError('Sabit fixture boundary ile çakışma')
        multipart.extend([('--'+BOUNDARY+'\r\n').encode(),
            ('Content-Disposition: form-data; name="'+name+'"\r\n').encode(),
            b'Content-Type: text/plain; charset=utf-8\r\n\r\n',raw,b'\r\n'])
    multipart.extend([('--'+BOUNDARY+'\r\n').encode(),
        b'Content-Disposition: form-data; name="attachment"; filename="note.txt"\r\n',
        b'Content-Type: text/plain\r\n\r\n',b'NOTE\n',b'\r\n',('--'+BOUNDARY+'--\r\n').encode()])
    return {'form':Body('application/x-www-form-urlencoded',form),
            'json':Body('application/json',data),'xml':Body('application/xml',xml),
            'multipart':Body('multipart/form-data; boundary='+BOUNDARY,b''.join(multipart))}

if __name__=='__main__':
    print(json.dumps({key:{'content_type':x.content_type,'content_length':x.content_length,
                          'body_text':x.data.decode('utf-8')} for key,x in bodies().items()},ensure_ascii=False,indent=2))
```

Davranış testleri (yerel dosya; yayın dışında).

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/POST)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc8259.html)
- [www.w3.org](https://www.w3.org/TR/xml/)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc7578.html)
- [docs.python.org](https://docs.python.org/3.14/library/xml.etree.elementtree.html)
- [docs.python.org](https://docs.python.org/3.14/library/email.parser.html)
