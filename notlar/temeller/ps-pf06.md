---
id: ps-pf06
title: Origin Site SOP CORS CSP ve postMessage Güven Sınırları
tur: ders
seviye: başlangıç
on_kosullar:
- PF03
- PF05
kaynaklar:
- https://portswigger.net/web-security/cors
- https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions
- https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy
- https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF03](ps-pf03.md), [PF05](ps-pf05.md)

**Seviye:** başlangıç  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Origin Site SOP CORS CSP ve postMessage Güven Sınırları

**Hedef:** Bir browser işlemi için “gönderilebilir mi”, “cookie eklenir mi”, “yanıt okunabilir mi” ve “işlem yetkili mi” sorularını ayrı cevaplamak. Ön koşullar PF03 ve PF05. Genel başvuru: Tarayıcı Güvenlik Modeli SOP CORS CSP (bu derleme dışında).

## Origin ve siteyi hesapla

Origin, HTTP(S) örneklerinde scheme–host–etkin port üçlüsüdür. Path farklılığı origin'i değiştirmez. SOP farklı origin'ler arasındaki script/DOM erişimini sınırlar; ağdaki bütün etkileşimi yasaklayan tek bir anahtar değildir. Yazma, gömme ve okuma farklı kurallara tabidir. [MDN same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy#cross-origin_network_access) temel ayrımı açıklar.

Schemeful site hesabında scheme ve public suffix kurallarıyla belirlenen registrable domain dikkate alınır; port origin kadar ayırt edici değildir. [Academy SameSite](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions#what-s-the-difference-between-a-site-and-an-origin) bu iki kapsamın farkını öğretir. Aşağıdaki temsili alanlara ağ isteği gönderilmedi; example.test burada ortak registrable domain olarak alınmıştır.

| Başlangıç | Hedef | Origin ilişkisi | Site ilişkisi |
|---|---|---|---|
| https://app.example.test/a | https://app.example.test/b | Aynı | Aynı |
| https://app.example.test | https://api.example.test | Farklı host | Aynı |
| https://app.example.test | https://app.example.test:8443 | Farklı port | Aynı |
| https://app.example.test | http://app.example.test | Farklı scheme | Farklı |
| https://app.example.test | https://other.test | Farklı host | Farklı |

Bir alt alanın adının “external” olması onu cross-site yapmaz. `external.example.test` ve `app.example.test` aynı scheme ile kullanıldığında aynı registrable domain içindedir. Sözcüğün çağrışımı yerine URL bileşenleri ve suffix kuralları hesaplanmalıdır.

## Dört ayrı kapı

Kendi eğitim ürünümüzde app.example.test bir rapor arayüzü, api.example.test ise JSON servisi olsun. Kullanıcı arayüzden raporun başlığını değiştiriyor.

1. Browser isteği o yöntem, header ve bağlamla gönderebiliyor mu?
2. İstek için cookie/credential seçimi ne yapıyor?
3. Servis, yanıtın çağıran script ile paylaşılmasına izin veriyor mu?
4. Servis, aktörün o raporu değiştirmesine izin veriyor mu?

CORS üçüncü soruyla yakından ilgilidir; nesne yetkilendirmesini hesaplamaz. [Academy CORS](https://portswigger.net/web-security/cors#what-is-cors-cross-origin-resource-sharing), CORS'u kontrollü paylaşım mekanizması olarak anlatır ve CSRF savunmasıyla eşitlemez. API'ye browser dışından bağlanan istemcinin CORS'u uygulaması zorunlu değildir; PF03'teki sunucu politikası her durumda gerekir.

## Preflight ve gerçek işlem

Temsilî arayüz PATCH ve JSON kullanınca browser önce uygun preflight gönderebilir:

~~~http
OPTIONS /reports/own-draft HTTP/1.1
Host: api.example.test
Origin: https://app.example.test
Access-Control-Request-Method: PATCH
Access-Control-Request-Headers: content-type
~~~

Bu istek raporu değiştirmez; çağıran bağlamın istek özellikleri hakkında izin sorar. Uygun preflight yanıtı gerçek PATCH'in başarılı veya yetkili olacağını garanti etmez. Gerçek isteğin kimliği, nesnesi ve iş durumu ayrıca kontrol edilir. Örnek trafik açıklama amaçlıdır; burada browser ile gönderilmedi.

Preflight gerektirmeyen bazı isteklerde iş etkisi oluşup yanıtın script'e açılması engellenebilir. “Console CORS hatası gösterdi, sunucuda hiçbir şey yapılmadı” çıkarımı bu yüzden yanlıştır. Kanıt planı server fixture durumuyla browser'ın okuyabildiği body'yi ayrı ölçmelidir.

## Cookie gönderimi ayrı bir eksendir

SameSite=Lax, bazı top-level ve safe-method navigasyonlarda cross-site gönderime izin verebilir; bütün cross-site etkileşimin reddi değildir. SameSite=None için Secure gerekir. Default Lax ile açıkça Lax yazılması arasında bazı browser'larda yakın zamanda oluşturulmuş cookie için fark olabilir. Bu sürüm/bağlam koşullarını tek bir evrensel davranış diye aktarma. Kaynak: [Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#samesitesamesite-value).

Eğitim ürününde api.example.test'e ait cookie'nin gönderilmesi, app.example.test'in onun değerini okuyabildiğini göstermez. HttpOnly cookie'yi script'e kapatırken browser ilgili isteğe ekleyebilir. Ayrıca SameSite ile Domain/Path ve credential mode kararları birlikte değerlendirilir; yalnız bir flag'e bakılarak bütün akış çözümlenmez.

## CSP belgenin yapabileceklerini daraltır

CSP, kaynak yükleme ve bazı yürütme davranışları için browser'a politika verir. `script-src`, `connect-src` ve `frame-ancestors` farklı konuları denetler. Bir CSP başlığı var diye bütün olası etkiler engellenmiş sayılmaz. Report-Only politika ihlali raporlayabilir fakat kendi başına engelleme yapmaz. Kaynak: [MDN CSP rehberi](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP#testing_your_policy).

Kendi statik rapor görüntüleyicimiz için örnek değerlendirme: inline script gerekmiyor, API bağlantısı yalnız aynı origin'e gidiyor, sayfa başka sitelerce frame içinde gösterilmiyor. Bu gereksinimler yazılmadan internetten bir CSP string'i kopyalamak sayfayı bozabilir veya gereksiz izinler açabilir. Düzeltme deneyi önce izinli işlevin çalışmasını, sonra istenmeyen yükleme/yürütmenin engellenmesini kontrol eder. CSP, hatalı HTML üretiminin kök düzeltmesinin yerine geçmez.

## postMessage için gönderici ve içerik

postMessage, farklı origin'lerdeki pencereler arasında açık bir iletişim yolu sağlar. Mesaj alıcısı beklenen origin'i, gerektiğinde beklenen Window referansını ve veri şemasını doğrulamalıdır. Gönderici de hedef origin'i mümkün olduğunda tam olarak belirtir. İzinli bir origin'den gelen içerik otomatik olarak her sink için güvenli olmaz. Kaynak: [postMessage güvenlik koşulları](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage#security_concerns).

Aşağıdaki saf kontrol fonksiyonu, çerçeveden yalnız kısa başlık mesajı kabul eden özgün sözleşme örneğidir; browser'da doğrulanmış mesajlaşma uygulaması değildir:

~~~javascript
function acceptedTitle(event, expectedWindow) {
  if (event.origin !== "https://widget.example.test") return null;
  if (event.source !== expectedWindow) return null;
  const value = event.data;
  if (!value || typeof value !== "object" || Array.isArray(value)) return null;
  if (value.type !== "title" || typeof value.text !== "string") return null;
  if (Object.keys(value).some(key => !["type", "text"].includes(key))) return null;
  if (value.text.length > 80) return null;
  return value.text;
}
~~~

Dönen metin bir normal elementin textContent'ine verilmek üzere tasarlanmıştır. Aynı metni daha sonra innerHTML'e vermek alıcı şemasının sağlamadığı bir güvence ister. `expectedWindow` uygulamanın önceden açtığı belirli frame/pencere referansı olmalıdır; olayın kendi source'u ile kendisini karşılaştırmak kontrol değildir.

## Kontrollü doğrulama ve yanlış pozitifler

Origin tablosu için browser'ın hesapladığı origin, request Origin header'ı ve response paylaşımı ayrı kaydedilir. Origin header'ının Repeater'da değiştirilmesi yalnız sunucunun o string'e yanıtını gösterir; gerçek browser davranışının kanıtı değildir. Credential'lı hassas yanıtın yanlış origin'e okunabilir hale geldiği iddiasında bunun browser düzeyinde gözlenmesi gerekir.

postMessage deneyinin negatifleri yanlış origin, doğru origin ama yanlış pencere, eksik type, sayı olan text ve aşırı uzun text'tir. Pozitif kontrol izinli origin+pencere+şema ile metnin doğru düğüme yerleşmesidir. Her şeyi reddeden handler bu pozitif kontrolü geçemez. Bu notta söz konusu browser deneyleri henüz yapılmadı; beklenen sonuçlar test planıdır.

## Alıştırmalar

1. app.example.test ile api.example.test farklı origin olduğu için mutlaka farklı site midir?
2. CORS hatası varken nesnenin başlığı değiştiyse hangi kanıt katmanları ayrılmalıdır?
3. CSP-Report-Only ihlal raporu, yürütmenin engellendiğini gösterir mi?
4. postMessage origin kontrolü doğru fakat içerik HTML olarak yorumlanıyor. İnceleme bitti mi?

> **Success:** Açıklamalı cevaplar
> 1. Hayır. Aynı scheme ve registrable domain ile cross-origin ama same-site olabilir.
> 2. İsteğin gönderimi, sunucunun yetki/iş etkisi ve browser'ın yanıtı script'e açması ayrı gözlemlerdir.
> 3. Hayır. Report-only politika gözlem içindir; uygulanmış engel ayrıca ölçülür.
> 4. Hayır. Güvenilen gönderici ve güvenli tüketim ayrı sınırlardır; veri şeması ve sink bağlamı da değerlendirilir.

Bu temel ders her CORS/SameSite/CSP varyantını veya tarayıcı sürümünü kapsamaz. Kaynakların ileri alt bölümleri ilgili Academy ailesinde açık tutulur; kullanıcı öğrenmesi ve hesap ilerlemesi bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cors)
- [portswigger.net](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions)
- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy)
- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage)
- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)
- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
