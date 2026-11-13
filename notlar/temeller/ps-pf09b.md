---
id: ps-pf09b
title: JWT Gösterimini Doğrulama ve Yetkiden Ayırmak
tur: ders
seviye: orta
on_kosullar:
- PF03
- PF09A
kaynaklar:
- https://www.rfc-editor.org/rfc/rfc7519.html
- https://www.rfc-editor.org/rfc/rfc7515.html
- https://www.rfc-editor.org/rfc/rfc8725.html
- https://www.rfc-editor.org/rfc/rfc9068.html
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Python 3.14.8; GraphQL September 2025; OAuth RFC 9700; OIDC Core errata
  set 2 (ilgili derslerde)
edition: null
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF03](ps-pf03.md), [PF09A](ps-pf09a.md)

**Seviye:** orta  
**Ürün sürümü:** Python 3.14.8; GraphQL September 2025; OAuth RFC 9700; OIDC Core errata set 2 (ilgili derslerde)  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı  

# JWT Gösterimini Doğrulama ve Yetkiden Ayırmak

## Amaç ve önceki bağ

JWT, iddiaların nasıl taşındığını söyler; uygulamanın kimi, hangi işlem için kabul edeceği ayrıca belirlenir. PF03 kimlik/yetki, PF09A code/access/ID token ayrımı ön koşuldur. Ders sonunda bir token içeriğini **görebilmek**, imzasını **doğrulamak**, profilini **kabul etmek** ve nesneye **izin vermek** arasındaki farkı açıklamalısın.

Mevcut JWT Güvenliği (bu derleme dışında) ileri nota geçiş sağlar. Bu derste gerçek token, anahtar veya imza üretilmez; signature doğrulayıcı yazılmaz. Çalıştırılan tek JWT bağlantılı kod, küçük zaman aralığı aritmetiğidir.

## Gösterim katmanı ve kriptografik katman

[RFC 7519 §3](https://www.rfc-editor.org/rfc/rfc7519.html#section-3) claim kümesini JWS ve/veya JWE yapısına bağlar. Yaygın compact JWS görünümü üç parçalıdır:

~~~text
base64url(header).base64url(payload).base64url(signature-or-MAC)
~~~

Bu bir gerçek token değildir. [RFC 7515 §3.1](https://www.rfc-editor.org/rfc/rfc7515.html#section-3.1), compact JWS'de korunan header, payload ve imza/MAC gösterimini tanımlar. İmza girdisi tam kodlanmış header/payload gösterimine bağlıdır. JSON alanlarını okuyup yeniden biçimlemek anlamı koruyabilir, fakat aynı imza baytlarını koruduğu varsayılamaz.

Base64URL bir encoding'dir; gizlilik sağlamaz. JWS bütünlük/imza veya MAC katmanı, JWE şifreleme katmanıdır. Her JWT'nin üç parçalı olduğunu söylemek doğru değildir; bu ders nested/JWE serialization ayrıntılarını uygulamaz. Kimlik token'ına benzeyen uzun bir string'in görünümü, hangi profiler tarafından kabul edildiğini göstermez.

MAC ortak sırla üretilir/doğrulanır; o sırrı bilen doğrulayıcı da yeni MAC oluşturabilir. Asimetrik imzada doğrulama anahtarı ile imza üretme anahtarı ayrıdır. [RFC 7515 §10.5](https://www.rfc-editor.org/rfc/rfc7515.html#section-10.5) bu güven ilişkisi farkını açıklar. Burada algoritma seçimi veya anahtar boyutu öneren yeni bir kriptografik tasarım yapılmıyor; kullanılan profil/kütüphane politikası esas alınmalıdır.

## Claim sözlüğünü anlamak

[RFC 7519 §4.1](https://www.rfc-editor.org/rfc/rfc7519.html#section-4.1), kayıtlı claim anlamlarını tanımlar. Bütün alanlar her olası JWT kullanımında otomatik zorunlu değildir; zorunluluk uygulama profilinden gelir.

| Alan | Sorduğu soru | Karıştırılmaması gereken |
|---|---|---|
| iss | Hangi issuer verdi? | Token içindeki URL'ye koşulsuz güvenme |
| sub | Hangi subject hakkında? | Bütün issuer'larda tek küresel kullanıcı adı değildir |
| aud | Amaçlanan alıcı kim? | Sadece doğru issuer olmak yetmez |
| exp | En geç hangi zamana kadar? | Bu ana eşitken kabul sürmez |
| nbf | Hangi andan itibaren? | exp ile aynı sınır kuralı değildir |
| iat | Ne zaman üretildi? | Tek başına son kullanma süresi değildir |
| jti | Mesaj/token kimliği nedir? | Sadece mevcut olması replay deposu kurmaz |

`aud` bir string veya string listesi olabilir; substring aramasıyla eşleşme aranmaz. NumericDate, Unix epoch'a göre saniye temelli değerdir ve kesirli sayı gösterebilir. Sahte “1970'ten 100–200 saniye” çizimimiz yalnız sınır aritmetiği için seçilmiştir; bugün kullanılabilir token iddiası değildir.

~~~text
nbf=100                      exp=200
   [----------------------------)
100 kabul penceresinde; 200 pencerenin dışında
~~~

İzin verilen saat toleransı bir profil/ürün kararıdır; sınırsız tolerans anlamına gelmez. Örneğin bir token'ın zaman penceresinde olması, onu doğru issuer'ın imzaladığını veya doğru audience için üretildiğini söylemez.

## Profil doğrulaması ve güvenilir anahtar seçimi

[RFC 8725](https://www.rfc-editor.org/rfc/rfc8725.html#section-3), izinli algoritma kümesinin doğrulayan tarafta tanımlanmasını, anahtarın issuer'a bağlanmasını ve farklı JWT amaçlarının ayrılmasını ister. Header'daki `alg`, doğrulayıcının her algoritmayı kabul etmesini emredemez. `kid` kontrollü anahtar kümesi içindeki seçim girdisidir; kendiliğinden dosya yolu veya uzak URL yetkisi değildir. Header/claim verileri doğrulama öncesi güvenilmeyen girdidir.

Öğretim için karar zinciri:

~~~mermaid
flowchart LR
    T["Sınırlı biçimde oku"] --> P["Beklenen profil ve tür"]
    P --> K["Güvenilir issuer/anahtar/algoritma politikası"]
    K --> S["Kriptografik doğrulama"]
    S --> C["Claim ve işlem bağları"]
    C --> A["Kaynak/nesne/eylem yetkisi"]
~~~

Bu çizim library çağrı sırasının birebir tarifi değildir; her kutunun sorumluluğunu ayırır. Bazı alanlar anahtar seçimi için önce parse edilir, fakat parse edilen değere güven kazanılmış olmaz. Issuer veya anahtar URL'sini token metninden kontrolsüz alıp ağ isteği yapmak bu dersin akışı değildir. Güvenilir metadata/konfigürasyon ve izinli anahtar kaynağı sınırı ayrı kurulmalıdır.

Doğru imza ile yanlış audience birlikte bulunabilir. Süresi geçerli ama yanlış türde token olabilir. Uygulama aynı issuer'ın ID token'ını ve access token'ını benzer JSON gördüğü için birbirinin yerine kullanmamalıdır. Profil kararları tek “signature_ok” boolean'ına indirgenemez.

## Access token profili ile ID token ayrımı

[RFC 9068 §2 ve §4](https://www.rfc-editor.org/rfc/rfc9068.html#section-4), OAuth JWT access token profiline özgü zorunlu alanları ve kabul koşullarını tanımlar. Bu profile uyan token imzalıdır; `none` kabul edilmez; typ `at+jwt` veya karşılık gelen media type biçimini taşır. Audience resource server'ı, ID token'da ise OIDC client audience'ı işaret eder. RFC 9068 her dünyadaki JWT için evrensel format değildir.

Özgün karar örneğimizde katalog API'si için beklenen audience `catalog-api`, issuer `https://id.example.test` olsun. Kaynak tarafının görebildiği claim'ler yeterli bağlamda değerlendirilir. Client'ın access token'ın iç düzenine bağımlı iş mantığı kurması uygun sözleşme değildir; issuer/resource server formatı değiştirebilir.

| Varsayımsal gözlem | Katalog API kararı için neden yeterli değil? |
|---|---|
| Payload JSON olarak açıldı | Kriptografik doğrulama yapılmadı |
| İmza beklenen anahtarla doğru | Audience/tür/süre ve eylem izni hâlâ gerekli |
| aud yalnız takvim-client | API amaçlanan alıcı değil |
| scope catalog.read | Belirli başka kullanıcının kitabına erişim vermez |
| exp geçerli, kullanıcı iptal edilmiş | Politikanın güncel iptal durumunu nasıl gördüğü ayrı |
| jti mevcut | Önceden kullanım kaydı denetlenmediyse tek kullanımlık garanti yok |

Bu tablo çalıştırılmış token denemesi değildir. Saklama, anahtar rotasyonu, JWKS cache ömrü, iptal ve replay tasarımı gibi konular gerçek sistemin yaşam döngüsüne bağlıdır. Kısa TTL riski sınırlayabilir ama iptal mekanizmasının eşdeğeri değildir.

## Yerel aritmetik neyi doğruladı

`pf09_models.numeric_date_window(100, 200, now)` sıfır toleranslı ve yalnız tam sayılı öğretim aralığıdır. `now=99` false; 100 ve 199 true; 200 false döner. Bozuk aralık ve bool zaman reddedilir. Bu fonksiyon NumericDate standardının bütün sayı biçimlerini değil, bilinçli dar fixture'ı işler.

> **Yayın dışında bırakılan kaynak bloğu:** Bu 2 satırlık yerel kaynak/çalıştırma/test bloğu kişisel çalışma dizinlerine bağlıydı. Yalnız yol metni değil, bloğun tamamı çıkarıldı. Ayrı proje ve test kaynakları bu sürümde dağıtılmıyor; bu bölüm tek başına çalıştırılabilir bir paket değildir.

Ortak altı test geçti. Çıktı açıkça `signature_checked=false` ve `token_accepted=false` der. Zaman karşılaştırması doğru olsa bile hiçbir token kabul edilmez. Gerçek JWT kütüphanesi, imza, JWKS veya OAuth servisi çalıştırılmadı. Test sonucu bu sınırın ötesine yükseltilmedi; kullanıcı/Academy hesabı durumu bilinmiyor.

Kaynak durum notu: RFC 7519/8725 metinlerinin seçili bölümleri okundu. Ayrı `/info/rfc7519` ve `/info/rfc8725` durum sayfaları bu araştırmada HTTP 429 döndürdü; tekrar zorlanmadı. Burada belirtilen normatif sürümler üzerinden öğretim yapıldı; durum sayfasına dayanarak bütün sonraki güncellemelerin tarandığı iddia edilmez.

## Alıştırmalar ve gerekçeli çözümler

1. JSON'da role alanını okumak o yetkinin kazanıldığı anlamına gelir mi?
2. Aynı issuer'ın ID token'ı, doğru imzalı olduğu için katalog API'sinde yeterli midir?
3. `iat=100` tek başına token'ın 200'e kadar geçerli olduğunu söyler mi?
4. Zaman testi `true` döndüğünde bu kodda token kabul edilir mi?
5. İki servis aynı MAC sırrını doğrulama için biliyorsa biri diğerinden yalnız “okuyucu” olarak ayrılmış mıdır?

> **Success:** Çözümler
> 1. Hayır. Decode görünürlük sağlar; imza/profil/claim/nesne politikaları farklı kararlardır.
> 2. Hayır. Tür ve audience amaçları ayrıdır. Doğru imza yanlış kullanım bağlamını doğru yapmaz.
> 3. Hayır. iat üretim anıdır. Son kullanım ve maksimum yaş politikası ayrıca tanımlanır.
> 4. Hayır. Bu fonksiyon yalnız aralık hesabı yapar; çıktı token_accepted=false olarak kalır.
> 5. Hayır. MAC anahtarını bilen taraf yeni MAC de üretebilir. Güven ilişkisi asimetrik doğrulama anahtarı paylaşımından farklıdır.


## İlgili temel dersler

[PF09](ps-pf09.md) · [PF09A](ps-pf09a.md)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc7519.html)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc7515.html)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc8725.html)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9068.html)
