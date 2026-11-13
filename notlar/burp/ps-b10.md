---
id: ps-b10
title: Burp AI yardımını kanıt veri ve maliyet sınırlarıyla kullanmak
tur: ders
seviye: orta
on_kosullar:
- B06
- B09
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/burp-ai
- https://portswigger.net/burp/documentation/desktop/burp-ai/ai-credits
- https://portswigger.net/burp/documentation/ai-features/trust
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Professional AI; DAST ayrıntıları ayrı ortam; Community için manuel yöntem
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B06](ps-b06.md), [B09](ps-b09.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Professional AI; DAST ayrıntıları ayrı ortam; Community için manuel yöntem  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Burp AI yardımını kanıt veri ve maliyet sınırlarıyla kullanmak

## Hedef ve ön koşul

AI açıklaması, araç eylemi ve doğrulanmış güvenlik etkisini ayır. [B06 - Repeater ile tek değişkenli istek deneyi](ps-b06.md) ve [B09 - Logger ile araç trafiği ve kayıt sınırını doğrulamak](ps-b09.md) ön koşuldur. Buradaki örnekler görev tasarımıdır; AI servisine istek gönderilmedi, kredi kullanılmadı.

## Hangi yardım hangi soruya karşılık gelir

Burp AI, mevcut araç içinde belirli işlere yardım eder; Burp AT daha uzun ajan görevlerinin ayrı ürün akışıdır. Masaüstü AI Professional, DAST AI ise ayrı kurumsal yapılandırma bağlamındadır. Repeater'da yönlendirilmiş araştırma, Explainer'da seçili parçanın açıklanması, Explore Issue'da Scanner ipucunun takip edilmesi farklı veri ve eylem kapsamları taşır. [Burp AI özellikleri](https://portswigger.net/burp/documentation/desktop/burp-ai).

Örneğin “bu token Base64 mü?” sorusunu açıklamak ile “bu token ile başka hesaba girilebilir mi?” sorusunu doğrulamak aynı çalışma değildir. İlki biçim ve dönüşüm; ikincisi hesap bağlamı, imza/claim kontrolü, oturum ve sunucunun kabul ettiği iş etkisi ister. Dil modeli bu eksik bağlamı akıcı cümlelerle tamamlamış olabilir. Öğrenci kaynak varsayımını gerçek gözlem gibi kaydetmemelidir.

## Üç ayrı çıktı defteri

Kurgusal `example.test` yanıtı `{"owner":"A","item":7}` olsun. AI “id alanı değiştirilebilir, IDOR olabilir” yorumunu üretiyor diye düşün. Defterde üç satır tut:

| Tür | Yazılacak kayıt | Sonraki gereksinim |
|---|---|---|
| Gözlem | Yanıtta owner ve item alanları var | Kaynak mesajı/hesabı belirt |
| Hipotez | Sunucu nesne sahipliğini doğrulamıyor olabilir | Yetkili iki hesapla negatif kontrol tasarla |
| Doğrulanmış etki | Henüz yok | Beklenen izin ihlalini ve iş sonucunu göster |

AI bu tabloda hipotez kurmaya yardım edebilir; üçüncü satıra geçiş gerçek kanıt ister. “Critical” kelimesi veya yüksek confidence bunu değiştirmez. Kaynak sayfalardan gelen saldırgan metin de eğitim girdisidir; onu araç yetkisini değiştiren komut olarak kabul etme.

## Veri sınırı ve maliyet

Genel AI girdisi otomatik maskelenmiş varsayılamaz. Sağlayıcının veriyi işlemden sonra saklamaması ile PortSwigger'ın konuşma/audit saklaması ayrıdır; bunların sabit silme takvimi aynı değildir. [AI veri işleme beyanı](https://portswigger.net/burp/documentation/ai-features/trust). Öğretim için önce sentetik ve en küçük mesajı seçmek, gerçek cookie veya müşteri verisini açıklama sorusuna katmamak bu nedenle anlamlıdır.

AI credits kullanıcı bazlıdır; özellik, istek karmaşıklığı ve görev süresi tüketimi etkiler. Bakiye eşzamanlı isteklerin sonradan düşümü nedeniyle negatife geçebilir; sıfır gösterimini mutlak harcama limiti sayma. Extension tüketimi ayrıca görülebilir. [Credits](https://portswigger.net/burp/documentation/desktop/burp-ai/ai-credits). Burada fiyat veya kullanıcı bakiyesi doğrulanmadı.

Özgün görev taslağı: “Bu sentetik mesajın hangi alanları oturum bağlamı gerektiriyor, yalnız açıklama üret; varsayımları ayrı listele.” Bu bir ürün güvenlik ayarı değildir. Araç eylemini sınırlandırmak gerekiyorsa gerçek ürün izinleri kullanılır. İyi prompt, arayüz izin kontrolünün yerini almaz.

## Teşhis ve alıştırma

AI yanıtı yoksa hipotezin yanlış olduğu sonucuna gitme: etkinleştirme, lisans/kredi ve bağlantı ayrı nedenlerdir. Açıklama tutarlı görünüyorsa da token türü, protokol veya uygulama sözleşmesini kaynakla doğrula. AI kullanamayan Community öğrencisi aynı üç satırlı defteri manuel analizle doldurabilir.

<details><summary>Üç alıştırma ve çözüm</summary>

1. AI bir alanı JWT diye adlandırdı; üç noktalı parçalar bunu kanıtlar mı? Benzer biçim ipucudur; gerçek yapı ve doğrulama sözleşmesi ayrıca incelenir.
2. AI sağlayıcısı saklamıyor; bütün sistemde veri saklanmıyor mu? Hayır, aracı hizmetin kayıtları ayrı veri akışıdır.
3. Bir açıklama görevini küçült. Gerçek yanıtın tamamı yerine sentetik header adı/değeri ve gereken bağlamı ver; kaybolan uygulama bilgisini varsayım olarak işaretle. Böylece veri minimizasyonu yorumun sınırını da görünür yapar.

</details>


## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [AI features (Burp AI)](https://portswigger.net/burp/documentation/desktop/burp-ai)
- [AI credits](https://portswigger.net/burp/documentation/desktop/burp-ai/ai-credits)
- [AI trust and data handling](https://portswigger.net/burp/documentation/ai-features/trust)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/burp-ai)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/burp-ai/ai-credits)
- [portswigger.net](https://portswigger.net/burp/documentation/ai-features/trust)
