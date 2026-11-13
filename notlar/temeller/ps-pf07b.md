---
id: ps-pf07b
title: Template ve Serialization Sınırlarını Okumak
tur: ders
seviye: orta
on_kosullar:
- PF02
- PF05
kaynaklar:
- https://jinja.palletsprojects.com/en/stable/templates/
- https://jinja.palletsprojects.com/en/stable/api/
- https://docs.python.org/3.14/library/json.html
- https://docs.python.org/3.14/library/pickle.html
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Python 3.14.8; SQLite 3.54.0; Jinja2 3.1.6 (kullanıldığı yerde)
edition: null
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF02](ps-pf02.md), [PF05](ps-pf05.md)

**Seviye:** orta  
**Ürün sürümü:** Python 3.14.8; SQLite 3.54.0; Jinja2 3.1.6 (kullanıldığı yerde)  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı  

# Template ve Serialization Sınırlarını Okumak

## Amaç ve ortak soru

Bir veri string'i, ne zaman başka bir dilin kaynak kodu olarak yorumlanır? Template motoru ile serialization farklı işler yapar; ortak ön koşul bu geçişi fark etmektir. Template, güvenilir bir çıktı tarifini bağlam verisiyle birleştirir. Serialization bir veri yapısını taşınabilir gösterime çevirir; deserialization o gösterimden yeni değerler/nesneler kurar.

PF02 encoding ve PF05 HTML/DOM bilgisiyle başla. Mevcut XML Deserialization ve Parser Güvenliği (bu derleme dışında) notu ileri parser/güvenlik bağlantısıdır. Buradaki örnek sabit şablon, iki primitive alan ve küçük sentetik JSON kullanır; native nesne yükleme veya template exploit'i çalıştırmaz.

## Template kaynak kodu ile context verisi

[Jinja template belgesi](https://jinja.palletsprojects.com/en/stable/templates/#synopsis), ifadeleri çıktı üretimi, etiketleri akış ve bağlamı değişken değerleri için ayırır. Bu dersin sabit şablonu:

~~~jinja
<p>{{ title }}</p><span>{{ count }}</span>
~~~

Kaynak şablon uygulama geliştiricisine aittir. Context `title='Mavi & Yeşil', count=2` değerlerini taşır. Motor şablonu ayrıştırır, değişkenleri bulur ve sonucu üretir. Başlığın içinde `{{ count }}` metni varsa bu veri ikinci kez template kaynak kodu olarak değerlendirilmez; test çıktıda aynı metnin kaldığını gösterir.

~~~mermaid
flowchart LR
    T["Geliştirici kontrollü sabit şablon"] --> P["Template parse/compile"]
    D["Şema denetimli context verisi"] --> R["Render"]
    P --> R
    R --> H["HTML metni"]
    H --> B["Tarayıcının ayrı HTML yorumu"]
~~~

Bu iki yorumlayıcıyı ayır: template motoru sunucuda, HTML parser tarayıcıda çalışır. Template değerlendirmesi doğru olsa bile çıktı yanlış HTML bağlamında kullanılırsa başka bir problem oluşabilir. Client-side templating ise tarayıcıdaki başka bir motoru kullanır; aynı delimiter görünümü aynı güven sınırı anlamına gelmez.

## Escaping ve şablon yetkisi

[Jinja API](https://jinja.palletsprojects.com/en/stable/api/#basics) environment yapılandırmasını ve autoescape'i açıkça seçmeyi anlatır. Örnekte `autoescape=True` HTML bağlamı için seçildi, `StrictUndefined` eksik değişkeni sessizce boş göstermek yerine hata yapar. Bu iki seçenek farklı sorunları ele alır: biri çıktı karakterlerini, diğeri eksik context sözleşmesini.

`Mavi & Yeşil` başlığı `<p>Mavi &amp; Yeşil</p>` olarak üretilir. Tarayıcıda görünen metin ampersand içerir; kaynak HTML'deki karakter temsili değişmiştir. Bu `title` değerinin yetkili olduğunu, URL güvenliğini veya JavaScript string bağlamını doğrulamaz. Örnek yalnız HTML text node kullanır; attribute/URL/JS/CSS için bağlama özgü kurallar ayrıca gerekir.

Template kaynağına kullanıcı metni ekleyip yeniden derlemek, context verisi geçmekle aynı değildir. Autoescape, güvenilmeyen template programının çalıştırma yetkisini genel olarak sınırlayan sandbox yerine geçmez. `safe` işaretleri veya özel filtreler bağlam güvencesini değiştirebilir; bu örnekte kullanılmaz. Context'e uygulama servisleri veya gereksiz güçlü nesneler yerine yalnız ihtiyaç duyulan primitive değerler konur.

## Serialization veri ve nesne farkı

[Python pickle belgesi](https://docs.python.org/3.14/library/pickle.html) object hierarchy'nin byte akışına ve geri dönüşünü tanımlar; güvenilmeyen pickle yüklememeyi açıkça söyler. JSON nesnesi ise `{...}` biçimli veri haritasıdır; Python sınıfı örnekleme talebi değildir. Bu ayrım “binary kötüdür, text güvenlidir” gibi bir sınıflama değildir. Asıl soru parser'ın hangi nesne ve davranış yetkilerini kullanabildiğidir.

| Gösterim / adım | Taşınan bilgi | Tek başına sağlamadığı |
|---|---|---|
| UTF-8 veya Base64 | Bayt/metin temsili | Kimlik, bütünlük, izin |
| JSON | Veri tipleri ve alanlar | İş şeması, boyut veya alan yetkisi |
| Native object serialization | Dil/runtime nesne grafı bilgisi | Güvenilmeyen veriyi güvenli kılma |
| İmza/MAC | Uygun koşulda bütünlük/kaynak doğrulaması | İş izni veya doğru amaç |
| Şifreleme | Uygun koşulda gizlilik | Tek başına bütünlük ve doğru nesne davranışı |

JSON'u deserialize ettikten sonra `eval`, template compile, sorgu yapısı veya dosya yolu gibi yeni bir yorumlayıcıya aktarabilirsin; ilk formatın data-only olması sonraki yanlış geçişi engellemez. Bu nedenle dönüşüm hattının tamamı izlenir.

## Küçük ve açık JSON sözleşmesi

[json belgesi](https://docs.python.org/3.14/library/json.html), varsayılan parser'ın yinelenen isimlerde son değeri kullandığını ve NaN/Infinity uzantılarını kabul ettiğini açıklar. Bu ders bunları ürün sözleşmesi olarak seçmez: `object_pairs_hook` duplicate alanı, `parse_constant` standart dışı sabiti reddeder. JSON parser'ı başarıyla çalıştıktan sonra ayrı şema denetimi gelir.

Bu uygulama yalnız aşağıdaki iki alanı kabul eder:

~~~json
{"title":"Mavi & Yeşil","count":2}
~~~

`title` boş olmayan en çok 80 karakterlik Unicode metindir. `count` 0–10 tam sayıdır; `true`, Python'da bool'un int ilişkisine rağmen reddedilir. Bilinmeyen alan kabul edilmez. Tekil surrogate değerler reddedilir. Ham girdi en çok 1.024 bayttır. Bu küçük iki alanlı şema, bütün JSON dokümanları için genel şema motoru değildir.

Boyut limiti **parse öncesi** uygulanır; şema parse sonrası. Kaynak tüketimi için yalnız sonradan alan saymak yeterli olmayabilir. Parser derinlik hatası ValueError'a çevrilir; çalışma sırasında çok büyük/derin veri üretme veya yük testi yapılmadı. JSON nesnesinin sırası bu modelde iş kararı değildir.

## Çalıştırma ve test kanıtı

Ortamda önceden bulunan Jinja2 3.1.6 kullanıldı; paket kurulmadı. Python 3.14.8 üzerinde:

> **Yayın dışında bırakılan kaynak bloğu:** Bu 2 satırlık yerel kaynak/çalıştırma/test bloğu kişisel çalışma dizinlerine bağlıydı. Yalnız yol metni değil, bloğun tamamı çıkarıldı. Ayrı proje ve test kaynakları bu sürümde dağıtılmıyor; bu bölüm tek başına çalıştırılabilir bir paket değildir.

Gözlenen çıktı `<p>Mavi &amp; Yeşil</p><span>2</span>` oldu. Dört test grubu HTML metin escaping'i, context'in ikinci kez işlenmemesini, eksik template değişkenini, veri şemasını, duplicate/NaN ve boyut retlerini doğruladı. Ortak suite toplam 12 testtir. Browser render veya native deserialization çalıştırılmadı; kaynak motoru/ürünü olmayan bir ortamda `ModuleNotFoundError` ortaya çıkabilir, bu hata template davranışı değildir.

## Kontroller ve sınırlar

Bir hata mesajı tek başına template code execution kanıtı değildir; eksik context veya normal syntax hatası olabilir. Base64 görünen bir alan da otomatik olarak pickle değildir. JSON'un başarıyla parse edilmesi, bütün alanların iş modeline uygun olduğunu kanıtlamaz. İyi kontrol aynı fixture'da izinli veriyle beklenen çıktıyı ve sınırı aşan veriyle belirli ret davranışını karşılaştırır.

Bu not tam Jinja dilini, sandbox implementasyonunu, YAML/XML parser ayarlarını veya gadget zincirlerini kapsamıyor. Amaç güvenlik derslerine girmeden veri/kaynak/çıktı katmanlarını ayırabilmektir. İlgili ileri notlara geçerken motor ve runtime sürümü ayrıca doğrulanmalıdır.

## Alıştırmalar ve gerekçeli çözümler

1. `title='{{ count }}'` verisi neden 2 olarak görüntülenmiyor?
2. Autoescape açıkken kullanıcının template kaynağını seçmesine izin vermek aynı güvenceyi sağlar mı?
3. `count=true` JSON olarak geçerliyken bu uygulama neden reddeder?
4. İmzalı bir nesnenin içeriği her iş akışında otomatik güvenilir midir?

> **Success:** Çözümler
> 1. Kaynak şablon bir kez ayrıştırıldı; title yalnız context değeridir. İkinci compile/render aşaması yoktur.
> 2. Hayır. Çıktı encoding'i ile template programının kullanabildiği yetkiler ayrı sınırlar. Bu model yalnız geliştirici kontrollü kaynağı derler.
> 3. Format geçerliliği iş şemasından daha geniştir. Adet sözleşmesi exact int ister; bool ayrı anlam taşır.
> 4. Hayır. İmzanın doğruluğu, issuer/amaç/izin/süre politikasını veya deserialize edilen nesnenin davranışını tek başına doğrulamaz.


## Tam çalışan örnek


```python
"""Güvenilir sabit Jinja şablonu ve kısıtlı data-only JSON modeli."""
import json
from jinja2 import Environment, StrictUndefined

ENVIRONMENT = Environment(autoescape=True, undefined=StrictUndefined)
TEMPLATE = ENVIRONMENT.from_string('<p>{{ title }}</p><span>{{ count }}</span>')


def unique_object(pairs):
    result = {}
    for key, value in pairs:
        if key in result:
            raise ValueError('Yinelenen alan')
        result[key] = value
    return result


def reject_constant(value):
    raise ValueError('Standart dışı sayı: ' + value)


def load_record(data: bytes) -> dict:
    if not isinstance(data, bytes) or len(data) > 1024:
        raise ValueError('En çok 1024 bayt gerekli')
    try:
        value = json.loads(data.decode('utf-8'), object_pairs_hook=unique_object,
                           parse_constant=reject_constant)
    except (UnicodeDecodeError, json.JSONDecodeError, RecursionError) as error:
        raise ValueError('Geçersiz JSON') from error
    if not isinstance(value, dict) or set(value) != {'title', 'count'}:
        raise ValueError('Tam olarak title ve count gerekli')
    title = value['title']
    if (not isinstance(title, str) or not title.strip() or len(title) > 80 or
            any(0xD800 <= ord(c) <= 0xDFFF for c in title)):
        raise ValueError('Başlık geçerli kısa Unicode metin olmalı')
    if type(value['count']) is not int or not 0 <= value['count'] <= 10:
        raise ValueError('Adet 0–10 tam sayı olmalı')
    return value


def render_record(data: bytes) -> str:
    record = load_record(data)
    return TEMPLATE.render(**record)


if __name__ == '__main__':
    raw = json.dumps({'title': 'Mavi & Yeşil', 'count': 2}).encode('utf-8')
    print(render_record(raw))
```

## İlgili temel dersler

[PF07](ps-pf07.md) · [PF07A](ps-pf07a.md)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [jinja.palletsprojects.com](https://jinja.palletsprojects.com/en/stable/templates/)
- [jinja.palletsprojects.com](https://jinja.palletsprojects.com/en/stable/api/)
- [docs.python.org](https://docs.python.org/3.14/library/json.html)
- [docs.python.org](https://docs.python.org/3.14/library/pickle.html)
