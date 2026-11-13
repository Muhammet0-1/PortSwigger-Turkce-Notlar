---
id: ps-b97
title: DAST status checker seçicisini oturum kanıtı olarak tasarlamak
tur: ders
seviye: orta
on_kosullar:
- B28
- B79
- B96
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/recorded-logins
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B28](ps-b28.md), [B79](ps-b79.md), [B96](ps-b96.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST status checker seçicisini oturum kanıtı olarak tasarlamak

## Hedef ve ön koşul

[B28 - Recorded login tekrarını ve başarısız authenticated kapsamı teşhis etmek](ps-b28.md), [B79 - DAST pre scan kontrolünde erişim giriş ve kapsam kanıtını ayırmak](ps-b79.md) ve [B96 - Recorded login adımlarında selector önceliği ve tarayıcı durumunu ayırmak](ps-b96.md) sonrasında status checker'ın aradığı işareti hangi iddiayı desteklediğiyle eşleştir. DAST Cloud/Self-hosted kaynakları incelendi; gerçek sayfa, credential veya pre-scan kullanılmadı. B28 temel login modelini, B79 bağlantı ön kontrolünü anlatır; burada doğrulama işaretinin seçiciliği ve kanıt ömrü derinleştirilir.

## Confirmation bir karar kuralıdır

Status checker belirtilen URL'de oturum açıkken bulunan işareti arar. Confirmation text düz metin, CSS veya XPath olabilir. [Durum kontrolü](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/recorded-logins#status-checker), [seçenekler](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/recorded-logins#confirmation-text-options).

Özgün uygulamada kamu sayfası üst menüde “Hesap” yazıyor; girişten sonra kişiye özel hesap paneli oluşuyor olsun. Kamu metni iyi bir ayırt edici değildir. Metni bulan kontrol gerçek oturum durumuyla çelişebilir. Buna karşılık yalnız giriş sonrası panelde bulunan bir öğeyi seçmek daha iyi bir hipotezdir; yine de varsayımı kontrollü durumlarla sınamak gerekir.

Karar kuralını P(sayfa) olarak yazalım. İstenen özellik yalnız oturum açık sayfada doğru olması değildir: oturum kapalı sayfada da yanlış olmalıdır. Bu iki yön, yanlış pozitif ile yanlış negatifi ayrı düşünmeye yardım eder. Tek başarılı örnek, kuralın iki sınıfı ayırdığını göstermez.

## Selector kopyalamak anlamını doğrulamak değildir

Belge geliştirici araçlarından CSS/XPath kopyalamayı ve uygun olduğunda CSS'i tercih etmeyi anlatır. [Selector edinme](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/recorded-logins#finding-css-or-xpath-selectors). Kopyalanan yolun kararlı veya oturuma özel olduğu ise ayrı sorudur.

Özgün karşıörnekte otomatik kopyalanan yol sayfanın üçüncü kutusunu seçiyor. Yeni bir duyuru kutusu eklenince üçüncü konum farklı içerik olur. Başka bir locator ise panelin anlamlı kimliğini hedefler. İki yöntem o gün aynı öğeyi bulsa da değişime dayanıklılığı aynı değildir. Bu karşılaştırma ürünün locator çözümleme kodunu test etmez; doğrulama kuralını tasarlamayı öğretir.

Aşağıdaki tabloyu gerçek çıktı yerine tasarım beklentisi olarak kullan:

| Sentetik durum | Aranan kişiye özel panel | Yorum |
|---|---|---|
| Oturum kapalı | Yok | Olumsuz kontrol |
| Beklenen hesapla açık | Var | Temel olumlu kontrol |
| Başka hesapla açık | Var olabilir | Hesap kimliği kanıtı sınırlı |
| Süresi dolmuş, eski görünüm kalmış | Belirsiz | Tazelik ayrıca incelenmeli |

Panel varlığı tek başına rolü, tenant'ı veya tüm sayfalara yetkiyi kanıtlamaz. Daha seçici bir işaret kullanmak bu geniş iddiaları kendiliğinden eklemez.

## Hata görüntüsü zamanlı ve sınırlı bir kayıttır

Pre-scan adım görüntüleri 14 gün tutulur. Status checker başarısızlığında ekran görüntüsü ve HTTP yanıtı görülebilir; yeniden kayıt edinmek yeni pre-scan gerektirir. [Replay incelemesi](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/recorded-logins#reviewing-a-recorded-login).

Özgün olayda dün başarısız olmuş bir login bugün düzeltilmiş olsun. Dünkü görüntü bugün aynı hatanın sürdüğünü ispatlamaz; bugünkü görünüm de dünkü başarısızlığı silmez. Kanıt defterinde tarih, script sürümü, doğrulama URL'si, locator ve gözlem sonucu ayrı tutulur. Görüntü artık sunulmuyorsa bundan “önceden hiç kayıt yoktu” sonucu çıkmaz.

Yanıt incelemek de semantik yorum ister: formu göstermesi login akışının tamamlandığını, 200 kodu başarılı kimlik doğrulamayı garanti etmez. Hangi aşamada alındığı bilinmeyen bir ekran tek başına bütün replay zincirinin sonucu sayılamaz. B79'daki gerçek ağ etkinliği sınırı burada da geçerlidir; ders sırasında yeni kontrol başlatılmadı.

## Script ve doğrulama kuralı beraber sürümlenir

Recorded login düzenlenirken script/label yanında status checker URL ve işareti de değişebilir. Recorded login her durumda Burp tarayıcısı kullanır; genel crawl/audit tarayıcı seçimi bu özel yürütümü kapatmaz. [Düzenleme](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/recorded-logins#editing-recorded-logins), [manual kayıt](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/recorded-logins#adding-manually-recorded-login-sequences-to-new-sites).

Özgün sürüm kaydını çift olarak düşün: etkileşim S2, karar kuralı P2. Yalnız S2 etiketini saklamak P1'in yanlışlıkla kullanılmasını gizleyebilir. Aynı görünen “başarılı” etiketi farklı karar kurallarına dayanmışsa iki scan'in auth kapsamını doğrudan eşitleme. Bu ders böyle bir farkı teşhis edecek defteri tasarladı; ürün içinde başarı ölçmedi.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Her sayfada “Hesap” var. Başarılı text eşleşmesi neyi kanıtlar? Yalnız metnin bulunduğunu; oturuma özgülük ayrıca gerekir.
2. Kişisel panel başka hesapta da var. Beklenen tenant doğrulandı mı? Hayır; kontrolün kanıt kapsamı hesabı ayırmayabilir.
3. Tabloya P1 düz metin ve P2 panel selector'ı için beklenen sonuç sütunları ekle. Oturum kapalı satırında P1 doğru, P2 yanlışsa P1'in ayırt edemediği somutlaşır. Bunlar sentetik beklentilerdir, gerçek test sonucu değildir.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Using recorded logins](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/recorded-logins)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/recorded-logins)
