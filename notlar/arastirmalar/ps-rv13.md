---
id: ps-rv13
title: API Ekleme Yolunun Değişiminde Eski Kayıt ve Hizmet Kimliğini Korumak
tur: ders
seviye: orta
on_kosullar:
- B80
- B82
- B84
- B55
kaynaklar:
- https://portswigger.net/burp/releases/dast-2026-2
- https://portswigger.net/burp/releases/dast-2026-1
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: DAST 2026.1 Stable — 2 Şubat; 2026.2 Stable — 23 Şubat 2026
edition: DAST; tanım hostu ve taranan API kimliği ayrı
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B80](../burp/ps-b80.md), [B82](../burp/ps-b82.md), [B84](../burp/ps-b84.md), [B55](../burp/ps-b55.md)

**Seviye:** orta  
**Edition:** DAST; tanım hostu ve taranan API kimliği ayrı  
**Ürün sürümü:** DAST 2026.1 Stable — 2 Şubat; 2026.2 Stable — 23 Şubat 2026  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# API Ekleme Yolunun Değişiminde Eski Kayıt ve Hizmet Kimliğini Korumak

## Hedef ve tarihli değişim

[DAST API tanımında dosya URL ve sürüm kapsamını izlemek](../burp/ps-b80.md) tanım ile uygulama arasındaki farkı, [DAST toplu API eklemede ortak ayarın çoğalan etkisi](../burp/ps-b84.md) toplu eklemenin ortak ayar etkisini açıklar. Bu ders o ekranların adımlarını tekrar etmez. Amaç eski bir çalışma kaydıyla yeni ekleme yolunu karşılaştırırken hangi kimliklerin ve kanıtların korunması gerektiğini anlamaktır.

| Release ve kanal | Yayımlanma | Duyurulan geçiş |
|---|---|---|
| [DAST 2026.1 Stable](https://portswigger.net/burp/releases/dast-2026-1) | 2 Şubat 2026 | Çoklu tanım/URLyi tek workflowda doğrulama ve ortak config uygulama |
| [DAST 2026.2 Stable](https://portswigger.net/burp/releases/dast-2026-2) | 23 Şubat 2026 | GraphQL URLyi doğrudan API türü olarak ekleme; tanım hostu için credential |

Bu iki satır aynı özelliğin iki adı değildir. İlki toplu çalışma yolunu, ikincisi GraphQL için önceki web-app workaroundunun yerine doğrudan API eklemeyi anlatır. Eski kayıtların otomatik dönüştürüldüğü veya yeni kaydın eskisinin tüm sonuç geçmişini devraldığı bu kısa gövdelerde söylenmez.

## Eski workaroundu doğru sınıflandır

2026.2 öncesindeki açıklanan workaround, web app site oluşturup GraphQL URLyi oraya vermektir. Yeni yetenek aynı URLyi API türleriyle tutarlı ekleme yoluna taşır. Bu, eski bütün sonuçların geçersiz olduğunu veya yeni yolda kapsamın otomatik eşit kaldığını göstermez.

Özgün arşiv örneğinde W-7 adlı eski kayıt web-app akışıyla, A-3 adlı yeni taslak doğrudan API yoluyla ilişkilendirilmiş olsun. Aynı hizmete işaret etmeleri aynı DAST site kimliği oldukları anlamına gelmez. İki raporu birleştirmeden önce uygulama/ortam kimliği, kullanılan ekleme yolu, auth bağlamı ve etkin kapsam karşılaştırılır. Bu örnek gerçek bir migration veya site oluşturma işlemi değildir.

Bir öğrenci eski rapordaki başlığı API diye yeniden adlandırarak yeni ürün yeteneğiyle üretilmiş gibi sunabilir. Bu, geçmiş gözlemin koşulunu değiştirir. Daha doğru kayıt “eski web-app yolu, şu uygulama sürümü ve şu kapsam” bilgisini korur; yeni gözlem varsa ayrıca bağlar. Görünen adı düzeltmek geçmişteki çalıştırma yolunu değiştirmez.

## Site kimliği ve mantıksal hizmet kimliği

Özgün eşleme defteri:

| Alan | Eski kayıt | Yeni taslak | Karşılaştırma amacı |
|---|---|---|---|
| Mantıksal hizmet | Kitaplık | Kitaplık | Aynı iş alanı mı? |
| Ortam | Hazırlık H1 | Bilinmiyor | Aynı deployment mı? |
| Ekleme yolu | Web app workaround | Doğrudan GraphQL API | Hangi araç yolu? |
| Ürün site kimliği | W-7 | A-3 | Aynı nesne mi? |
| Etkin kapsam | K1 | İncelenmedi | Ölçüm karşılaştırılabilir mi? |

Tablodaki boşluklar URL eşitliğiyle doldurulmaz. Özellikle aynı hizmetin farklı ortamlarda aynı yol isimlerini kullanması kolaydır. Daha az bulgu görmek, farklı ekleme yolunun daha iyi veya daha kötü olduğunu tek başına kanıtlamaz. Kapsam ve kimlik farkı önce açıklanmalıdır. [DAST yeniden test ve trendlerde kaybolan bulgunun anlamı](../burp/ps-b55.md) sonuç karşılaştırmasının sınırını tamamlar.

## Tanım hostuna giriş ayrı bir teslim adımıdır

2026.2 URL ile verilen tanım dosyası korumalı sunucudaysa host credential sağlamayı ekler. Bu işlem dosyayı edinmek içindir; taranacak API endpointlerine ait rolün yerine geçmez. [DAST API kimliğinde tanım erişimi token yenileme ve yetki kapsamı](../burp/ps-b82.md) güncel kimlik sözleşmesini anlatır.

Özgün akışta doküman sunucusu D, uygulama servisi U olsun. D'den tanım alınamaması, U'nun işlevsel olarak kapalı olduğunu göstermez. D'den başarılı alım ise U'da doğru aktörle işlem yapıldığını göstermez. İki hata kaydı ayrı tutulur: tanım teslimi ve uygulama kimliği. Bu ayrım özellikle eski workarounddan yeni ekleme yoluna geçerken yeni bir credential alanının yanlış amaçla doldurulmasını teşhis etmeye yarar.

Credentialın kendisini deftere koymak gerekmez. D-rolü ve U-rolü gibi soyut etiketler, hangi yetkinin hangi amaç için kullanıldığını açıklar. Bu görev gerçek dosya URLsi, kullanıcı adı veya tokenla işlem yapmadı.

## Toplu akış tek bir atomik sonuç diye varsayılmaz

2026.1 sihirbazı tanımları doğruladığını, auth şemalarını algıladığını ve ortak ayarlar uyguladığını bildirir; parse/erişim sorunları için açıklayıcı hata verir. Fakat bu release metni bütün grubun tek transaction içinde ya tamamen yaratıldığını ya da tamamen geri alındığını söylemez. Böyle bir all-or-nothing garantisi uydurulmaz.

Özgün geçiş modelinde üç kaynak için bağımsız teslim kaydı vardır; nihai grup özeti bu kayıtların üstüne kurulur. Yalnız toplu işlemin adını not etmek, hangi kaynağın hangi siteye bağlı olduğunu geri getirmez. B84teki kaynak→site ilişkisi burada tarihli bir geçişi denetlemenin ön koşuludur. Öğrenci aynı tanımın eski ve yeni yolla iki kez görünmesini iki bağımsız güvenlik gözlemi saymamalıdır.

## Alıştırmalar

> **Question:** 1. Eski W-7 ve yeni A-3 aynı URLyi taşıyor; aynı test mi?
> Ürün kimliği, ortam, ekleme yolu, auth ve kapsam eşitliği bilinmeden söylenemez. URL yalnız bir alanı eşitler.

> **Question:** 2. Tanım hostu için credential eklendi; API rolü de tamam mı?
> Hayır. Dosya teslimi ile API endpoint kimliği ayrı amaçlardır. B82 bu farkı ayrıntılandırır.

> **Question:** 3. Toplu import sihirbazı var; bütün batch atomik mi?
> Bu release böyle bir garanti vermiyor. Öğe sonuçları ve kaynak→site eşlemesi görünür tutulmalı; eksik davranış varsayılmamalıdır.

## Kaynak ve doğrulama sınırı

30 Ekim 2026 tarihinde belirtilen kamu release gövdeleri okundu. Bağlı ürün sayfaları, paketler ve Chromium belgeleri bu partide okunmuş veya çalıştırılmış sayılmadı. Örnekler özgün masa başı modelleridir; gözlenen ürün sonucu değildir. Ürün kurulumu, site oluşturma, import, scan, pre-scan, login veya hesap işlemi yapılmadı. Kullanıcının editionı, kurulu sürümü, lisansı ve öğrenme durumu bilinmiyor. Anonim indirme arayüzünün lisans mesajı bu durumları belirlemez.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-2)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-1)
