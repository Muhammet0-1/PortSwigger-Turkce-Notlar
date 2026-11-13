---
id: ps-pf09a
title: OAuth ve OIDC Rollerini İşleme Bağlamak
tur: ders
seviye: orta
on_kosullar:
- PF03
- PF04
- PF09
kaynaklar:
- https://www.rfc-editor.org/rfc/rfc6749.html
- https://www.rfc-editor.org/rfc/rfc7636.html
- https://www.rfc-editor.org/rfc/rfc9700.html
- https://openid.net/specs/openid-connect-core-1_0.html
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Python 3.14.8; GraphQL September 2025; OAuth RFC 9700; OIDC Core errata
  set 2 (ilgili derslerde)
edition: null
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF03](ps-pf03.md), [PF04](ps-pf04.md), [PF09](ps-pf09.md)

**Seviye:** orta  
**Ürün sürümü:** Python 3.14.8; GraphQL September 2025; OAuth RFC 9700; OIDC Core errata set 2 (ilgili derslerde)  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı  

# OAuth ve OIDC Rollerini İşleme Bağlamak

## Amaç ve iki ayrı kullanım

Bir uygulamanın başka bir API'ye sınırlı erişim alması ile bir kullanıcının uygulamaya giriş yapması aynı protokol sonucu değildir. PF03 kimlik/yetki ayrımını, PF04 TLS/güven sınırını, PF09 API alıcısını temel al. Bu ders “hangi değer hangi tarafa, hangi işleme bağlı gidiyor?” sorusunu öğretir.

Mevcut OAuth 2.0 ve OpenID Connect (bu derleme dışında) ileri notuna başlangıçtır. Bütün alan adları `example.test` altında kurgusaldır; authorization/token endpointine bağlanılmadı. Gerçek kullanıcı, code, cookie veya token kaydedilmedi.

## Roller ve artefaktların alıcısı

[RFC 6749 §1.1–1.2](https://www.rfc-editor.org/rfc/rfc6749.html#section-1.1) yetki devrindeki rolleri ayırır. Özgün örneğimizde öğrenci, takvim uygulamasına kitap listesini okuma izni verir:

| Rol | Örneğimiz | Görev |
|---|---|---|
| Resource owner | Öğrenci | Korunan veriye erişim devrine taraf |
| Client | Takvim uygulaması | Sınırlı API erişimini ister |
| Authorization server | Kimlik/izin hizmeti | İşleme uygun code/token üretir |
| Resource server | Katalog API | Gelen access token ve nesne iznini değerlendirir |
| Tarayıcı | Öğrencinin user agent'ı | Redirect akışını taşır; bir server rolü değildir |

Bu roller farklı hostlarda olabilir; aynı ürünün parçaları da olabilir. Client sözcüğü yalnız tarayıcı anlamına gelmez. Scope `catalog.read` gibi erişim kapsamını ifade eden uygulama sözleşmesidir; scope adı tek başına tüm nesneler üzerinde sınırsız yetki vermez.

| Artefakt | Amaçlanan kullanım |
|---|---|
| Authorization code | Client'ın token endpointinde değiştirdiği ara değer |
| Access token | Resource server'a korunan kaynak isteği |
| Refresh token | Uygunsa token endpointinde yeni erişim değeri isteme |
| ID token | OIDC client/RP için kimlik doğrulama sonucu |

ID token'ı API'ye access token diye göndermek bu ayrımı bozar. Access token'ın JWT olması şart değildir; formatı client'ın giriş yaptığı kullanıcıyı çıkarmak için kendi kendine yorumlama sözleşmesi sayılmaz. Tam token içerik politikası PF09B'nin konusudur.

## OIDC ne ekler

[OIDC Core](https://openid.net/specs/openid-connect-core-1_0.html#CodeFlowSteps), OAuth üzerine kimlik katmanı ekler. `openid` scope ile başlayan OIDC işleminde ID token client'a doğrulama sonucu taşır. Client/RP beklenen issuer, audience, zaman ve akış bağını değerlendirir. Kullanıcıyı yalnız görünen e-posta metniyle başka hesaba bağlamak bu model değildir; kalıcı kimlik eşlemesinin hangi issuer/subject çiftine dayandığı açıklanmalıdır.

Code flow'da nonce opsiyonel bir request parametresidir; **gönderilmişse** ID token'da bulunmalı ve beklenen değerle eşleşmelidir. “Her OIDC akışında her zaman zorunlu” ve “opsiyonel olduğu için kontrol edilmez” ifadelerinin ikisi de yanıltıcıdır. Bu ders her işlem için nonce kullanmayı tasarım tercihi olarak seçer; diğer akışların kuralları aynı değildir.

## Normal code akışının öğretim çizimi

Aşağıdaki çizim kendi takvim senaryomuz içindir; eksiksiz bir OIDC istemci implementasyonu değildir. `STATE_A`, `NONCE_A`, `CODE_A` adları gerçek değerler değil rol etiketidir.

~~~mermaid
sequenceDiagram
    participant B as Tarayıcı
    participant C as Takvim client
    participant A as Authorization server
    participant R as Katalog API
    B->>C: Giriş/izin işlemini başlat
    C->>C: İşlem A ve bağlarını sakla
    C-->>B: Authorization yönlendirmesi
    B->>A: code isteği + challenge + state + nonce
    A-->>B: Kayıtlı callback'e code + state
    B->>C: Callback
    C->>C: İşlem ve callback bağını denetle
    C->>A: code + verifier ile token isteği
    A-->>C: Access token ve OIDC ID token
    C->>C: ID token ve işlem koşullarını doğrula
    C->>R: Access token ile izinli kaynak isteği
~~~

Callback'in gelmesi başarılı login demek değildir. Önce yanıtın doğru başlayan işleme ait olması, token cevabının doğru issuer/istemci için olması ve gerekli doğrulamaların geçmesi gerekir. Başarıdan sonra client kendi uygulama oturumunu kurar; authorization server'ın tarayıcı oturumu ile bu yerel oturum ayrı durumlardır. Hata/iptal hâlinde yarım işlem temizlenmeli, eski callback yeni oturumun kararı sayılmamalıdır. Bunlar AP03'teki durum modeliyle ilişkilendirilebilen öğretim kararlarıdır; AP03 OAuth protokolünü uygulamaz.

## PKCE state ve nonce aynı şey değildir

[RFC 7636 §4](https://www.rfc-editor.org/rfc/rfc7636.html#section-4.2) PKCE'de verifier'dan challenge hesaplanmasını ve code ile ilişkilendirilmesini tanımlar. S256 için ASCII verifier'ın SHA-256 özeti, padding'siz Base64URL gösterime çevrilir. Verifier authorization isteğine gönderilmez; token değişiminde kullanılır. Biçim 43–128 unreserved ASCII karakterdir; doğru uzunluk yeterli rastgelelik kanıtı değildir.

| Bağ | Nerede kontrol edilir? | Öğretim sorusu |
|---|---|---|
| state ↔ başlayan tarayıcı işlemi | Client callback işleme | Gelen yanıt hangi bekleyen işleme ait? |
| challenge/verifier ↔ code | Authorization server token değişimi | Code'u başlatan bağ korunmuş mu? |
| nonce ↔ ID token | OIDC client doğrulaması | Kimlik cevabı beklenen işlemle eşleşiyor mu? |

[RFC 9700 §2.1–2.1.1](https://www.rfc-editor.org/rfc/rfc9700.html#section-2.1.1), public client'larda PKCE'yi zorunlu, confidential client'larda önerilen koruma olarak belirtir. CSRF savunması gerekir; güvenilebilen PKCE/OIDC nonce koşulları yoksa kullanıcı aracına bağlı tek kullanımlık state kullanılır. Bu ders üçünün bağını birlikte izler; bir alanın varlığını diğer bütün kontrollerin kanıtı saymaz. Nonce, public client için çalınmış code'un token endpointinde kullanılmasını PKCE'nin yaptığı şekilde engellemez.

Public client, sır saklama yeteneği sınırlı istemcidir. Uygulama bundle'ına secret koymak onu confidential yapmaz. Confidential client'ın güvenilir backend'de credential koruması ayrı bir özelliktir; PKCE onu otomatik olarak kullanıcı veya client authentication yerine geçirmez.

## Yerel S256 hesabı

`pf09_models.py` içindeki `pkce_s256` yalnız bir hesaplamadır. Demo verifier `Mavi-Kitap-Dersi-` metninin üç tekrarından oluşur; herkese açık, deterministik ve gerçek akış için uygun olmayan fixture'dır. Gözlenen challenge:

~~~text
JlydV1mWJ2Vbon0slls-x1oij-pBTo2QOjETQS-FMFU
~~~

Doğrulamada [RFC 7636 Appendix B](https://www.rfc-editor.org/rfc/rfc7636.html#appendix-B) kamu test vektörünün beklenen sonucu da eşleşti. Ayrıca 43/128 sınırları, geçersiz karakterler ve iki farklı fixture'ın farklı özeti sınandı. Bu hash testi code'un tek kullanımlığını, client bağını, redirect kaydını veya gerçek sağlayıcının doğrulamasını sınamaz. Tam kod PF09'da ve `10 - Temeller/Ornekler/pf09_models.py` dosyasındadır.

> **Yayın dışında bırakılan kaynak bloğu:** Bu 1 satırlık yerel kaynak/çalıştırma/test bloğu kişisel çalışma dizinlerine bağlıydı. Yalnız yol metni değil, bloğun tamamı çıkarıldı. Ayrı proje ve test kaynakları bu sürümde dağıtılmıyor; bu bölüm tek başına çalıştırılabilir bir paket değildir.

Ortak 6 test geçti; üçü PKCE hesaplama/biçim koşullarıyla ilgilidir. Testler sırasında dış servis, token üretimi veya kullanıcı oturumu yoktur.

## Kontroller ve güncellik sınırı

Redirect URI, kayıtlı değerle uygun exact eşleşmeye tabi olmalıdır; native localhost port istisnası gibi koşullar standarda özeldir. Wildcard veya “benzer hostname” mantığıyla genellenmez. RFC 9700 ayrıca resource owner password grant'ını kullanmamayı zorunlu kılar; access token'ı authorization response içinde döndüren implicit yaklaşımı genel olarak önermemektedir. Ders normal code akışı üzerinde kalır; bütün grant türlerini uygulamış sayılmaz.

Kendi fixture incelemesinde doğru işlem pozitif kontroldür. Yanlış state, doğru hesaplanmayan verifier, farklı nonce veya beklenmeyen issuer için token kullanımı ve oturum kurulumu oluşmamalıdır. Bu tablo **önerilen kontrol tasarımıdır; burada yürütülen OAuth test paketi değildir**. Bir callback'in 400 dönmesi tek başına bütün bağların korunduğunu göstermez.

Okunan kaynaklar RFC 6749, RFC 7636, RFC 9700 ve OIDC Core 1.0 errata set 2'nin belirtilen bölümleridir. Tam protokol uyumluluğu, discovery/JWKS yaşam döngüsü, hesap bağlama ve refresh token rotasyonu bu temel dersin tamamlanmış kapsamı değildir. Bağımsız RFC/OIDC okuması da aynı nonce ve PKCE ayrımını doğruladı.

## Alıştırmalar ve gerekçeli çözümler

1. Callback'ten CODE_A geldiğinde bunu kitap API'sine göndermek neden yanlış alıcı seçimidir?
2. PKCE biçim testinden geçen 43 tane `a` karakteri gerçek verifier için yeterli midir?
3. Nonce istekte gönderilmiş ama ID token'da yoksa “opsiyonel” diyerek devam edilebilir mi?
4. Takvim oturumu ile kimlik sağlayıcının oturumu neden tek bir boolean olarak tutulmamalıdır?

> **Success:** Çözümler
> 1. Code token endpointi için ara artefakttır; API access token ve nesne izni bekler. İsimlerinin ikisinde de token/kimlik çağrışımı olması amaçlarını birleştirmez.
> 2. Hayır. Biçim geçerli, tahmin edilebilirlik çok yüksektir. Fixture hesabı gerçek işlemde gereken rastgele üretimi ve korunmayı modellemez.
> 3. Hayır. Opsiyonellik istekte kullanıp kullanmama aşamasındadır; gönderildiyse karşılık ve eşleşme doğrulanmalıdır.
> 4. Süre, iptal ve işlem tarafları farklıdır. Birinin devam etmesi diğerinin doğru biçimde kurulmuş/geçerli olduğunu göstermez.


## İlgili temel dersler

[PF09](ps-pf09.md) · [PF09B](ps-pf09b.md)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc6749.html)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc7636.html)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9700.html)
- [openid.net](https://openid.net/specs/openid-connect-core-1_0.html)
