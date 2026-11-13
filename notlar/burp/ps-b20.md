---
id: ps-b20
title: Macro bağımlılıkları CSRF ve yanıt çıkarımı
tur: ders
seviye: orta
on_kosullar:
- B19
- PF02
- PF03
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/settings/sessions/macros
- https://portswigger.net/burp/documentation/desktop/settings/response-extraction
- https://portswigger.net/burp/documentation/desktop/settings/sessions/session-handling-rules
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Community / Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B19](ps-b19.md), [PF02](../temeller/ps-pf02.md), [PF03](../temeller/ps-pf03.md)

**Seviye:** orta  
**Edition:** Community / Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Macro bağımlılıkları CSRF ve yanıt çıkarımı

## Hedef

[B19 - Session rule sırası araç URL ve parametre kapsamı](ps-b19.md) sonrasında değişen token'ın önceki yanıttan nasıl türetileceğini ve yanlış türetmenin hangi testi bozacağını açıklamak. HTTP form/JSON, encoding ve session ön koşulları gerekir. Macro kaydı ve **Test macro** işlemi gerçek istek üretebilir; burada hiçbiri çalıştırılmadı. Kaynak Community/Professional etiketlidir.

## Macro bir kayıt videosu değildir

Macro, Proxy history'den seçilen isteklerin sıralı dizisidir. Her öğenin cookie alışverişi ve parametre bağımlılığı yapılandırılır. Sabit değer ile önceki yanıttan türetilen değer farklıdır. Otomatik analiz ilişki önerebilir, fakat uygulamanın token sözleşmesini bilmez. [Macro editor](https://portswigger.net/burp/documentation/desktop/settings/sessions/macros).

Özgün yerel akış:

```text
GET /training/form  -> yanıt: csrf=T1, session=A
POST /training/save -> csrf=T1, session=A
GET /training/check -> kaydın beklenen değeri
```

T1 gerçek token değildir. İkinci turda form T2 veriyorsa eski T1'i tekrar kullanmak reddedilebilir. Formdan T2 çıkarıp cookie'yi başka hesaba çevirmek de aynı şekilde başarısız olabilir. Token tazeliği ile session bağlamı beraber korunmalıdır.

## Kaynak konumunu doğru tanımla

Standart form/link alanlarında isim ve URL ilişkisi kullanılabilir. JavaScript string'i veya başka konum için custom parameter location gerekebilir. Çıkarılan değerin URL-encoded olup olmadığı yanlış işaretlenirse ikinci encode sonucu değişebilir. Re-analyze ilişkileri tekrar bulmaya yardım eder; Test macro gerçek request/response ve türetilen değerleri gösterir. Yalnız “test geçti” demek yerine hangi değerin nereden alındığını incele.

[Response extraction rules](https://portswigger.net/burp/documentation/desktop/settings/response-extraction) başlangıç/son delimiter, offset/uzunluk veya regex capture group seçenekleri sunar. Sabit offset, başına değişken banner eklenince yanlış alanı kesebilir. Delimiter her yanıtta iki kez bulunuyorsa ilk eşleşme yanlış formdan gelebilir. Başarılı extraction, doğru token anlamına gelmez.

## Pozitif negatif ve değişken biçimli örnek

Üç temsilî yanıt tasarla: geçerli formda T1; aynı formda açıklama satırı eklenmiş T2; login sayfasında hiç csrf yok. İlk ikisinde doğru değerin çıkarılması, üçüncüde yokluk/error davranışı beklenir. Token bulunamadığında eski değerle sessiz devam etmek yanlış test üretir. HTML layout değiştiğinde regex'i körce genişletmek yerine bağlamı daralt.

URL agnostic token gerçekten uygulama sözleşmesiyse URL mismatch toleransı düşünülebilir; aksi halde başka eylem için üretilmiş token'ı taşımak bağımlılığı bozar. Post-request macro ise asıl isteğin ardından adımları tamamlayabilir ve araca son macro yanıtı döndürülebilir. Böyle bir düzende ekrandaki yanıtın hangi isteğe ait olduğunu açıkça etiketle. [Rule editor macro davranışı](https://portswigger.net/burp/documentation/desktop/settings/sessions/session-handling-rules#run-a-post-request-macro).

## Alıştırmalar

<details><summary>Çözümler dahil üç uygulama görevi</summary>

1. Formdaki token offset=120'de; yeni banner ekleniyor. Sabit offset neden kırılır? Konum içerikle kayar; delimiter/grup ve negatif örnek gerekir.
2. `A%2BB` zaten encoded, bir daha encode edildi. Olası değer? `A%252BB`; decoded `A+B` ile aynı ham mesaj değildir.
3. Yukarıdaki üç yanıta extraction beklentisi yaz. Geçerli T1/T2 doğru alan; login yanıtında başarısız/yok. Üçüncü kontrol olmadan regex'in login sayfasından yanlış metni alması fark edilmeyebilir.

</details>


## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Macro editor](https://portswigger.net/burp/documentation/desktop/settings/sessions/macros)
- [Response extraction rules](https://portswigger.net/burp/documentation/desktop/settings/response-extraction)
- [Session handling rule editor](https://portswigger.net/burp/documentation/desktop/settings/sessions/session-handling-rules)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/sessions/macros)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/response-extraction)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/sessions/session-handling-rules)
