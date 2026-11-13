---
id: ps-pf09
title: API ve GraphQL Sözleşmesini Veri Akışıyla Okumak
tur: ders
seviye: orta
on_kosullar:
- PF01
- PF02
- PF03
- PF07
kaynaklar:
- https://www.rfc-editor.org/rfc/rfc8259.html
- https://graphql.org/learn/schema/
- https://graphql.org/learn/queries/
- https://graphql.org/learn/validation/
- https://graphql.org/learn/execution/
- https://graphql.org/learn/response/
- https://graphql.org/learn/authorization/
- https://graphql.org/learn/security/
- https://spec.graphql.org/September2025/
- https://spec.graphql.org/
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Python 3.14.8; GraphQL September 2025; OAuth RFC 9700; OIDC Core errata
  set 2 (ilgili derslerde)
edition: null
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](ps-pf01.md), [PF02](ps-pf02.md), [PF03](ps-pf03.md), [PF07](ps-pf07.md)

**Seviye:** orta  
**Ürün sürümü:** Python 3.14.8; GraphQL September 2025; OAuth RFC 9700; OIDC Core errata set 2 (ilgili derslerde)  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı  

# API ve GraphQL Sözleşmesini Veri Akışıyla Okumak

## Amaç ve öğrenme sırası

Bir API isteğinin başarılı parse edilmesi, şemaya uyması, yetkili olması ve iş etkisinin başarıyla oluşması dört ayrı karardır. PF01 HTTP, PF02 gösterim ve PF03 yetki bilgisiyle başla; PF07 veritabanı katmanına giden yolu açıklar. Bu ders REST tarzı küçük bir sözleşmeyi ve GraphQL'in şema→operation→resolver akışını karşılaştırır.

İleri bağlantılar API Güvenliği ve Bug Bounty (bu derleme dışında) ve GraphQL Güvenliği (bu derleme dışında) notlarıdır. AP02'de çalışan yerel API/yetki modeli vardır. Buradaki GraphQL örnekleri **tasarlanmış temsilî belgeler**; gerçek GraphQL sunucusunda yürütülmedi. Yerel kod yalnız JSON body gösterimini doğrular.

## API bir route listesinden fazlasıdır

Bu dersin kitap servisini düşün: `GET /books/b-17` okur; `PATCH /books/b-17` yalnız title değiştirir. Kimlik bağlamı, hangi alanların değişebileceği, bilinmeyen id, eski revizyon, boyut ve hata politikası sözleşmenin parçalarıdır. `/books` gibi bir isim veya JSON yanıtı, bir API'yi kendiliğinden REST ilkelerine uygun yapmaz.

| Katman | Sorulacak soru | Katalog örneği |
|---|---|---|
| Taşıma/gösterim | Hangi yöntemde hangi body kabul? | PATCH + JSON |
| Sözdizimi | Veri parse edilebiliyor mu? | Geçerli JSON nesnesi |
| Şema | Alan ve tip doğru mu? | title kısa string; owner değiştirilemez |
| Yetki | Bu aktör bu nesne/alanı kullanabilir mi? | Sahiplik ve takım |
| İş durumu | Eylem şu anda geçerli mi? | Güncel revizyon, düzenlenebilir durum |
| Sonuç | Hangi veri/etki dışarı çıkacak? | Yalnız izinli alanlar |

JSON'da `"7"`, `7`, `true`, `null`, liste ve nesne ayrı değerlerdir. [RFC 8259 §3–4](https://www.rfc-editor.org/rfc/rfc8259.html#section-3), veri türlerini ve nesne isimlerinin benzersizliği önerisini tanımlar. Duplicate alan politikaları tüketicilerde farklılaşabilir. Parse başarısı bir iş şeması değildir; PF07B'nin exact alan/tip kontrolü bunun küçük çalışan örneğidir.

Versiyon değiştiğinde yalnız URL değil alanların zorunluluğu ve anlamı da değişebilir. Pagination'da `limit` sınırı, sıralama anahtarı ve devam işaretinin hangi sorguya bağlı olduğu belirtilmelidir. Bunlar bu hayali servisin tasarım kararlarıdır; bütün API'lerde tek zorunlu biçim yoktur.

## GraphQL şeması ve değer tipleri

[Şema rehberi](https://graphql.org/learn/schema/) bir servisin seçilebilir alan ve tip sözleşmesini açıklar. Bizim özgün SDL örneğimiz:

~~~graphql
type Query {
  book(id: ID!): Book
}
type Book {
  id: ID!
  title: String!
  editorNote: String
}
~~~

`Query.book` kök alan; id onun argümanıdır. `Book` dönen nesne tipidir. `ID!`, null olmayan kimlik girdisi demektir; o nesneye erişim yetkisi anlamına gelmez. `book` nullable seçildiği için kitap bulunamadığında veya belirlenmiş politika gereği sonuç üretilemediğinde null dönebilir. `editorNote` nullable, `title` non-null sözleşmesindedir.

| Tip | İzin verilen biçim örneği | Sınır |
|---|---|---|
| String | `"Mavi"` veya null | İş uzunluğu kuralını tanımlamaz |
| String! | `"Mavi"` | Null olamaz; boş string ayrı iş kuralıdır |
| [String] | null, boş liste, null elemanlı liste | Liste ve eleman nullable |
| [String!]! | Boş liste veya yalnız non-null stringler | Boş olmayan listeyi zorunlu kılmaz |

Şema veritabanı şeması değildir. Bir alan hesaplanabilir, başka servisten gelebilir veya yetki nedeniyle üretilmeyebilir. Enum sınırlı değer kümesi, input object girdi alanları, interface/union ortak veya alternatif nesne biçimleri sağlar; bu ders onların bütün ayrıntılarını uygulamaz.

## Operation argüman ve variable ayrımı

[Sorgu rehberi](https://graphql.org/learn/queries/) alan seçimi, argüman, operation adı, alias ve variable kavramlarını ayırır. Kendi normal sorgumuz:

~~~graphql
query BookCard($id: ID!) {
  book(id: $id) { id title }
}
~~~

Variable sözlüğü `{"id":"b-17"}`dir. Değer sorgu kaynak metnine birleştirilmez. `BookCard` gözlenebilirlik için anlamlı bir operation adıdır; kullanıcı rolü veya yetki etiketi değildir. Selection set yalnız istenen alanları söyler. Alan seçimi, sunucunun veri açıklama politikasına tabi kalır.

`query` okuma, `mutation` durum değişikliği, `subscription` zaman içinde sonuç akışı için operation türleridir. İsimlendirme tek başına implementasyonun yan etkisiz olduğunu kanıtlamaz; resolver davranışı önemlidir. Subscription bağlantısının açık kalması, rol ve oturum süresinin sonsuza dek geçerli olduğu anlamına gelmez.

Alias yanıt anahtarını değiştirir; aynı alanın farklı argümanlarla istenmesini ifade edebilir. Fragment tekrar kullanılan alan grubudur. Bunlar yeni bir yetki vermez. **Tek dokümanda birden fazla operation olması hepsinin yürütülmesi değildir:** [Eylül 2025 GetOperation](https://spec.graphql.org/September2025/#GetOperation()) seçilen operation adını kullanır; seçim olmadan çoklu operation request error doğurur. HTTP düzeyinde batch desteği ayrı server/transport özelliğidir. Alias, çoklu operation ve HTTP batch birbirine karıştırılmamalıdır.

## Parse validate execute ve yanıt

[Validation](https://graphql.org/learn/validation/) sözdiziminden sonra şemaya göre uygunluğu; [Execution](https://graphql.org/learn/execution/) alan resolver'larının değeri üretmesini açıklar. Öğrenme için akış:

~~~mermaid
flowchart LR
    H["HTTP/JSON kabulü"] --> P["GraphQL parse"]
    P --> V["Şema validation ve variable coercion"]
    V --> E["Seçilen operation"]
    E --> R["Resolver + iş/yetki katmanı"]
    R --> O["data ve errors"]
~~~

Olmayan alanı istemek validation hatasıdır; bu, veritabanında o kolona erişildiğini göstermez. Nesne dönen alanın alt alan seçimine ihtiyacı vardır. Resolver, mevcut nesne, argümanlar ve güvenilir request context'i üzerinden bir sonraki değeri üretir. Alan nesne ise alt seçimlere, scalar ise son değere ulaşılır.

[Response rehberi](https://graphql.org/learn/response/) request error ile yürütme sırasındaki field error'u ayırır. İlkinde resolver'lar çalışmadan `errors` dönebilir; ikincisinde kısmi `data` ve `errors` birlikte bulunabilir. Non-null alan üretilmezse hata en yakın nullable üst sınıra taşınabilir; yalnız “alanı null yap” kadar basit değildir.

Temsilî normal yanıt `{"data":{"book":{"id":"b-17","title":"Mavi Atlas"}}}` olabilir. Belirli izin politikasında `book:null` ile `errors` dönebilir; bu hata biçimi burada uygulama tasarımı örneğidir, standart tüm authorization retleri için tek yanıtı zorunlu kılmaz. HTTP 200 görmek bütün resolver'ların başarılı olduğunu veya mutasyonun istediğin iş etkisini ürettiğini kanıtlamaz. GraphQL çekirdek standardı belirli HTTP status/transport seçimini bütünüyle tanımlamaz.

## Yetki ve kaynak bütçesi

[Authorization rehberi](https://graphql.org/learn/authorization/) politikanın iş katmanında ortak bir otoritede tutulmasını önerir. Aynı kitabı `book(id:)` ve bir ilişki alanı üzerinden okumak, nesne/alan yetkisini atlayamaz. Context'teki aktör, istemcinin variables içindeki kendi beyanından türetilmemelidir. Alan tipinin `ID!` olması kimlik doğrulaması değildir.

[Security rehberi](https://graphql.org/learn/security/) sayfalama, derinlik, genişlik/batch ve maliyet bütçelerini ayrı ele alır. Az derin bir sorgu çok sayıda alan isteyebilir; tek HTTP isteği çok iş üretebilir. Küçük öğretim hesabı: 3 takımın her biri için 4 kitap seçmek 12 kitap nesnesi üretir; HTTP istek sayısı 1 olsa da alt iş sayısı farklıdır. Bu bir yük ölçümü veya sunucunun gerçek maliyet fonksiyonu değildir.

Introspection, şema bilgisini açıklayan normal özelliktir. Açık olması tek başına yetki ihlali değildir; kapatılması da nesne politikasını kurmaz. Hata ayrıntısı, request sınırları, cache bağlamı ve nesne izinleri birlikte ele alınır. Bu derste introspection sorgusu gönderilmedi ve kaynak tüketimi testi yapılmadı.

## Yerel gösterim ve doğrulama sınırı

~~~http
POST /graphql HTTP/1.1
Host: example.test
Content-Type: application/json
Content-Length: 120

{"query":"query BookCard($id: ID!) { book(id: $id) { id title } }","operationName":"BookCard","variables":{"id":"b-17"}}
~~~

Bu tasarlanmış mesaj gönderilmedi. Header satırları gerçek iletimde CRLF ile ayrılır; 120 değeri yalnız tek satırlı body'nin UTF-8 bayt uzunluğudur, sonuna ek satır eklenmez. `pf09_models.py` bu JSON'u üretti, tekrar parse ederek variables'ın query metninden ayrı kaldığını sınadı. GraphQL parser/schema execution doğrulanmadı; ortamda GraphQL paketi kurulmadı.

> **Yayın dışında bırakılan kaynak bloğu:** Bu 2 satırlık yerel kaynak/çalıştırma/test bloğu kişisel çalışma dizinlerine bağlıydı. Yalnız yol metni değil, bloğun tamamı çıkarıldı. Ayrı proje ve test kaynakları bu sürümde dağıtılmıyor; bu bölüm tek başına çalıştırılabilir bir paket değildir.

Ortak suite 6 testtir; diğerleri PF09A'da PKCE ve PF09B'de zaman aralığını sınar. Metadata'daki yerel doğrulama bu küçük kod sınırını ifade eder; GraphQL uyumluluğu veya token kabulü anlamına gelmez. [Sürüm listesi](https://spec.graphql.org/) kontrol tarihinde Eylül 2025'i son release, Eylül 2026 metnini working draft olarak gösterdi. Ders kararlı Eylül 2025 sözleşmesini esas alır.

## Alıştırmalar ve gerekçeli çözümler

1. `ID!` denetimini geçen b-17 için neden ayrıca nesne izni gerekir?
2. `[String!]!` boş listeyi reddeder mi?
3. İki operation içeren dokümanda operationName yoksa iki iş mi yapılır?
4. HTTP 200 ve `errors` birlikteyse bütün isteğin veri etkisini nasıl yorumlarsın?
5. Introspection kapalıysa bir kitabın başka kullanıcı tarafından okunması engellenmiş midir?

> **Success:** Çözümler
> 1. Tip, kimliğin söz dizimini/nullable koşulunu belirler; aktör–nesne ilişkisini belirlemez.
> 2. Hayır. Liste null olamaz ve elemanları null olamaz; sıfır eleman geçerlidir. Minimum adet ayrı iş kuralıdır.
> 3. Hayır. Seçim gerektiren request error oluşur. HTTP batch başka bir implementasyon özelliğidir.
> 4. Hata türü, errors.path, dönen data ve kalıcı iş durumu ayrı değerlendirilir; 200 tüm alanların başarı kanıtı değildir.
> 5. Hayır. Şemanın keşfedilebilirliği ile nesne erişim politikası farklı sınırlardır.


## Ortak yerel modelin tam kodu


```python
"""Yalnız yerel temsil/arithmetic: GraphQL sunucusu veya token doğrulayıcı değildir."""
import base64
import hashlib
import json
import re

QUERY = 'query BookCard($id: ID!) { book(id: $id) { id title } }'


def graphql_body(book_id: str) -> bytes:
    if not isinstance(book_id, str) or not re.fullmatch(r'b-[0-9]{1,6}', book_id):
        raise ValueError('Bu fixture b-sayı kimliği bekler')
    return json.dumps({'query': QUERY, 'operationName': 'BookCard',
                       'variables': {'id': book_id}},
                      ensure_ascii=False, separators=(',', ':')).encode('utf-8')


def pkce_s256(verifier: str) -> str:
    # Biçim denetimi entropi kanıtı değildir; demo sabit ve kamuya açıktır.
    if not isinstance(verifier, str) or not re.fullmatch(r'[A-Za-z0-9._~-]{43,128}', verifier):
        raise ValueError('Verifier 43–128 unreserved ASCII karakter olmalı')
    hashed = hashlib.sha256(verifier.encode('ascii')).digest()
    return base64.urlsafe_b64encode(hashed).rstrip(b'=').decode('ascii')


def numeric_date_window(nbf: int, exp: int, now: int) -> bool:
    """Sıfır toleranslı tam sayı zaman örneği; token kabul kararı DEĞİLDİR.

    RFC NumericDate kesirli değerleri de kapsayabilir; bu aritmetik demo daha dar.
    İmza, issuer, audience, token türü, kaynak ve kullanıcı izni denetlenmez.
    """
    if any(type(value) is not int for value in (nbf, exp, now)) or nbf >= exp:
        raise ValueError('Geçerli tam sayı aralığı gerekli')
    return nbf <= now < exp


def demo():
    body = graphql_body('b-17')
    verifier = 'Mavi-Kitap-Dersi-' * 3
    return {'graphql_body': body.decode('utf-8'), 'body_bytes': len(body),
            'public_demo_challenge': pkce_s256(verifier),
            'time_windows': {str(t): numeric_date_window(100, 200, t)
                             for t in (99, 100, 199, 200)},
            'signature_checked': False, 'token_accepted': False,
            'network_requests': 0}


if __name__ == '__main__':
    print(json.dumps(demo(), ensure_ascii=False, indent=2))
```

### Testler


```python
"""Ağsız temsil/aritmetik testleri; protokol uyumluluğu veya auth testi değil."""
import json
import unittest
from pf09_models import graphql_body, pkce_s256, numeric_date_window, demo


class RepresentationTests(unittest.TestCase):
    def test_graphql_variables_are_json_data(self):
        body = graphql_body('b-17')
        data = json.loads(body)
        self.assertEqual(data['variables'], {'id': 'b-17'})
        self.assertEqual(data['operationName'], 'BookCard')
        self.assertNotIn('b-17', data['query'])
        with self.assertRaises(ValueError):
            graphql_body('unknown')

    def test_pkce_matches_public_rfc7636_appendix_b_vector(self):
        # Kaynak: https://www.rfc-editor.org/rfc/rfc7636.html#appendix-B
        verifier = 'dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk'
        self.assertEqual(pkce_s256(verifier), 'E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM')

    def test_pkce_format_bounds_and_ascii(self):
        for size in (43, 128):
            self.assertEqual(len(pkce_s256('a' * size)), 43)
        for value in ('a' * 42, 'a' * 129, 'a' * 42 + ' ', 'a' * 42 + 'ı'):
            with self.assertRaises(ValueError):
                pkce_s256(value)

    def test_pkce_changed_input_changes_this_fixture(self):
        a, b = pkce_s256('Mavi-Kitap-Dersi-' * 3), pkce_s256('Yesil-Kitap-Dersi-' * 3)
        self.assertNotEqual(a, b)
        self.assertNotIn('=', a)

    def test_time_interval_boundaries(self):
        self.assertFalse(numeric_date_window(100, 200, 99))
        self.assertTrue(numeric_date_window(100, 200, 100))
        self.assertTrue(numeric_date_window(100, 200, 199))
        self.assertFalse(numeric_date_window(100, 200, 200))
        with self.assertRaises(ValueError):
            numeric_date_window(200, 100, 150)
        with self.assertRaises(ValueError):
            numeric_date_window(100, 200, True)

    def test_demo_never_claims_token_acceptance(self):
        data = demo()
        self.assertFalse(data['signature_checked'])
        self.assertFalse(data['token_accepted'])
        self.assertEqual(data['network_requests'], 0)
        self.assertEqual(data['body_bytes'], len(data['graphql_body'].encode('utf-8')))


if __name__ == '__main__':
    unittest.main()
```

## İlgili temel dersler

[PF09A](ps-pf09a.md) · [PF09B](ps-pf09b.md)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc8259.html)
- [graphql.org](https://graphql.org/learn/schema/)
- [graphql.org](https://graphql.org/learn/queries/)
- [graphql.org](https://graphql.org/learn/validation/)
- [graphql.org](https://graphql.org/learn/execution/)
- [graphql.org](https://graphql.org/learn/response/)
- [graphql.org](https://graphql.org/learn/authorization/)
- [graphql.org](https://graphql.org/learn/security/)
- [spec.graphql.org](https://spec.graphql.org/September2025/)
- [spec.graphql.org](https://spec.graphql.org/)
