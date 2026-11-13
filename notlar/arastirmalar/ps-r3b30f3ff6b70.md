---
id: ps-r3b30f3ff6b70
title: Cookie öneklerinde ham ad normalizasyon ve backend gölgelemesi
tur: ders
seviye: ileri
on_kosullar:
- PF01
- PF02
- PF03
- PF06
- PF10
kaynaklar:
- https://portswigger.net/research/cookie-chaos-how-to-bypass-host-and-secure-cookie-prefixes
- https://www.rfc-editor.org/rfc/rfc6265.html
- https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](../temeller/ps-pf01.md), [PF02](../temeller/ps-pf02.md), [PF03](../temeller/ps-pf03.md), [PF06](../temeller/ps-pf06.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** ileri  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Cookie öneklerinde ham ad normalizasyon ve backend gölgelemesi

## Araştırma katkısı ve kapsam

Zakhar Fedotkin'in **Cookie Chaos** yazısı 3 Eylül 2025, 14:46 UTC'de yayımlandı ve aynı güncelleme zamanını gösteriyor. HTML gövdesi okundu; SteelCon videosu, Custom Action ve bağlı cookie-sandwich araştırması ayrıca incelenmedi. Yazı Unicode whitespace ve legacy parsing farklarının cookie adı güvenini nasıl bozabildiğini ele alır. [Birincil araştırma](https://portswigger.net/research/cookie-chaos-how-to-bypass-host-and-secure-cookie-prefixes)

Bu ders **açıklama amaçlıdır**. Browser cookie store, Django, ASP.NET, Tomcat veya Jetty üzerinde yeniden üretim yapılmadı. Makalede anılan davranışlar tarih/sürüm/yapılandırma koşullarıyla sınırlıdır; bir ürünün adını görmek güncel zafiyet kanıtı değildir.

## Cookie önekinin verdiği dar garanti

30 Ekim 2026 kontrolünde IETF sayfası `draft-ietf-httpbis-rfc6265bis-22` metnini ve yayın kuyruğu durumunu gösteriyordu; bu metni yayımlanmış yeni RFC numarası gibi sunmuyoruz. Önek sözleşmesinde `__Secure-`, güvenli origin'den Secure niteliğiyle kurulmayı; `__Host-` buna ek olarak `Path=/` ve Domain bulunmamasını gerektirir. Host cookie modeli port izolasyonu sağlamaz. [6265bis §4.1.3](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/)

Bu kurallar `HttpOnly` veya `SameSite` yerine geçmez. Tarayıcının bir cookie'yi kabul ederken yaptığı kontrol, sunucunun sonradan farklı bir metni aynı ad kabul etmesine izin vermez. Güvenilir uygulama için korunacak değişmez, sunucuda ayrıcalıklı ad olarak kullanılan adın istemcide denetlenen adla aynı kimlikte olmasıdır.

Özgün örneğimiz `__Host-lab` adını yalnız sentetik `SAFE` marker'ı için kullanır. Başına başka code point eklenmiş ikinci ad, ham bayt düzeyinde farklıdır. Backend bu farkı kaldırıp iki girdiyi tek ada indirgerse yeni eşdeğerlik sınıfı üretir. Bu, tarayıcıdaki asıl kaydın fiziksel olarak değiştirilmesiyle aynı olay olmayabilir; sunucu tarafında gölgeleme oluşabilir.

## Unicode whitespace dönüşümünün aşamaları

Overwriting Cookies with Unicode Whitespace bölümü tarayıcı ile sunucunun whitespace yorumunu karşılaştırır. [İlgili bölüm](https://portswigger.net/research/cookie-chaos-how-to-bypass-host-and-secure-cookie-prefixes) Dersi üç aşamaya böl: tarayıcı cookie adını nasıl saklıyor, taşıma sırasında hangi byte'ları gönderiyor, framework bu byte'ları hangi charset ve trimming kuralıyla yorumluyor?

Bir Unicode kod noktasını bir protokol byte'ıyla eşitleme. UTF-8 dizisi ile Latin-1 gibi bire bir byte→karakter dönüşümü aynı görünümü üretmez. Kaynakta farklı tarayıcı davranışları anılması bu yüzden önemlidir. Bir Python string'inde `strip()` sonucunu görmek, tarayıcıdan framework'e bütün dönüşüm yolunu doğrulamaz.

Özgün kâğıt kontrolünde ham ad, decode edilmiş ad ve trim sonrası ad üç ayrı sütunda tutulur. Normal kontrol gerçek `__Host-lab`, negatif kontrol ise görünür ve kaldırılmayan bir önek taşıyan başka addır. Yalnız “ekranda aynı görünüyor” gözlemi yeterli değildir; hangi adın uygulama tarafından seçildiği ayrıca gerekir.

## Cookie başlığı tekrarları ve seçim politikası

Tarayıcı Cookie başlığında Domain, Path, Secure ve HttpOnly niteliklerini tekrar göndermez. Sunucu bu nitelikleri yalnız gelen cookie-pair'den yeniden çıkaramaz. RFC 6265 aynı isimli cookie'lerde başlık sırasına güvenilmemesini belirtir. [RFC 6265 §4.2.2](https://www.rfc-editor.org/rfc/rfc6265.html#section-4.2.2)

İki farklı ham ad normalizasyondan sonra aynı ada dönüşüyorsa seçilecek değer bir sonraki karardır: ilk, son, liste veya ret. Kaynağın belirli framework için bildirdiği son-değer davranışı evrensel cookie kuralı değildir. Ters sırayla yapılan kontrol, hipotezin bu seçime bağımlılığını görünür kılar.

Özgün güvenlik politikası, oturum gibi kritik bir cookie adı için belirsiz çokluğu sessizce çözmek yerine kontrollü reddetmeyi seçebilir. Böyle bir kararın normal çoklu cookie kullanımını nasıl etkileyeceği ayrı iş gereksinimidir. Uygulama, bir katmanın ilk değerini doğrulayıp başka katmanın son değerini tüketmemelidir.

## Legacy parser yeni cookie sınırları üretebilir

Overwriting Cookies with legacy parsing bölümü, bazı eski yorumlama yollarında tek cookie değerinin başka ad/değer çiftleri gibi ayrılabilmesini inceler. [Legacy parsing](https://portswigger.net/research/cookie-chaos-how-to-bypass-host-and-secure-cookie-prefixes) Öğretim açısından fark, Unicode trim'den daha büyüktür: yalnız ad değişmez, çiftlerin sayısı ve sınırları değişebilir.

Özgün modelde tarayıcının bir kayıt olarak sakladığı `lab-wrapper` değerini backend iki kayıt diye ayırıyor olsun. Tarayıcı önek denetimini wrapper adında yapmıştır; sonradan ortaya çıkan iç ad aynı kabul denetiminden geçmemiştir. Düzeltme, modern kabul grameriyle parser davranışının tutarlı olmasıdır. Yalnız belli bir marker'ı regex ile yasaklamak bütün alternatif ayrışmaları kapattığını kanıtlamaz.

Legacy modu açan işaretin varlığı, doğru kütüphane/sürüm ve uygulamanın o sonucu kullanması birlikte gerekir. Bu nedenle başlıkta eski cookie biçimi görülmesi doğrudan başarılı önek atlatma sonucu değildir. Bu partide böyle başlık gönderilmedi.

## Full attack scenario hangi ek hatayı ister

Kaynağın tam senaryosu, parser çakışmasını cookie değerinin güvensiz çıktı bağlamına yansımasıyla birleştirir. [Full attack scenario](https://portswigger.net/research/cookie-chaos-how-to-bypass-host-and-secure-cookie-prefixes) İki farklı hata halkası vardır: yanlış cookie seçimi ve seçilen verinin tehlikeli tüketimi. Cookie gölgelemesi görüldü diye XSS otomatik kanıtlanmış olmaz.

Özgün bir yerel gösterim planında çıktı yalnız `SAFE` veya `OTHER` marker'ı olmalıdır. `OTHER` görünmesi ad seçiminde etkidir; script çalışması, oturum sabitleme veya ayrıcalık yükselmesi değildir. Session fixation için sunucunun seçilen oturum kimliğini kabul etmesi ve yaşam döngüsü koşulları; CSRF için token bağının nasıl bozulduğu ayrıca gösterilmelidir.

Makalede Django'nun raporu güvenilmeyen alt alan cookie'leri ve kendi güvenlik belgeleri bağlamında değerlendirdiği aktarılır. Teknik mekanizma ile vendor'ın güvenlik kabulü farklı kararlardır. Buradaki öğretim notu yeni bounty uygunluğu, severity veya güncel vendor açığı iddiası oluşturmaz.

## Düzeltme ve karşı örnek tablosu

Sunucunun güvenlik açısından önemli cookie adlarını kayıplı Unicode normalizasyonuyla birleştirmemesini sağla. Sınır katmanında kabul edilen byte/karakter dili ve kritik adlardaki duplicate politikası açık olsun. Oturumun sunucu tarafı geçerliliği, rotasyonu ve kullanıcı/tenant bağı korunmalıdır. Çıktıya giden cookie değeri güvenilmeyen veri olarak kalır.

| Özgün kontrol | Beklenen karar | Gösterdiği sınır |
|---|---|---|
| Tek doğru kritik ad | Normal marker | Uygulamanın çalıştığı baseline |
| Başka ham ad, trim sonrası benzer | Ayrı kalmalı veya ret | Kayıplı ad eşitleme |
| Kritik adın iki farklı değeri | Açık duplicate politikası | Katmanlar arası ilk/son seçim |
| Görünür sıradan başka ad | Kritik değeri değiştirmemeli | Tüm cookie varlığını neden sanmama |
| Düz metin çıktı sink'i | Veri olarak gösterim | Yanlış seçim ile XSS ayrımı |

Bu tablo test tasarımıdır; tarayıcı veya framework doğrulaması yapılmış sayılmaz. Alt alanlar arasında güven sınırı tasarlamak, yalnız bir prefix eklemekten daha geniştir. Prefix korumasını kaldırmak çözüm değildir; aynı ada verilen anlamın bütün zincirde korunması gerekir.

## Çözümlü alıştırmalar

**Kolay:** `__Host-` adını taşıyan her cookie otomatik HttpOnly midir?

> **Success:** Çözüm
> Hayır. Önek ve HttpOnly farklı koşullardır. `__Host-` için Secure, host-only ve Path=/ gereklidir; JavaScript erişimi ayrıca HttpOnly ile sınırlandırılır.

**Orta:** Tarayıcıda iki ayrı cookie adı var, backend'de tek ad görünüyor. “Tarayıcıdaki host-only cookie overwrite edildi” sonucunu neden hemen yazamazsın?

> **Success:** Çözüm
> Browser store değişmemiş olabilir; backend trim/decode ile iki adı birleştirmiş olabilir. Ham adlar, taşınan byte'lar ve uygulamanın seçtiği değer ayrı kanıttır. Gölgeleme ile fiziksel kayıt değişikliği ayrılmalıdır.

**Zor:** Son değer seçen parser önüne ilk değeri doğrulayan middleware konulmuş. Düzeltme için yalnız sıra değiştirmenin neden yetersiz olduğunu açıkla.

> **Success:** Çözüm
> Sıra farklı istemci/proxy koşullarında değişebilir ve iki bileşenin sözleşmesi hâlâ farklıdır. Tek ayrıştırılmış sonuç, ortak duplicate politikası ve kritik ad için kontrollü ret veya açık seçim gerekir. Aynı yanlış varsayımı ters sıraya taşımak tutarlılık sağlamaz.

## İlgili notlar

Cookie Session ve CSRF Güvenliği (bu derleme dışında) ve [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) temel oturum bağını tamamlar. Bağlı video/Custom Action ve tüm browser matrisi açık okuma/doğrulama kuyruğundadır. Kullanıcı öğrenme ve Academy hesap durumu bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/research/cookie-chaos-how-to-bypass-host-and-secure-cookie-prefixes)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc6265.html)
- [datatracker.ietf.org](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/)
