---
id: ps-b29
title: Scanner bulgusunu confidence ve karşı kontrollerle değerlendirmek
tur: ders
seviye: orta
on_kosullar:
- B26
- B27
- PF10
- PF03
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/running-scans/results/issues
- https://portswigger.net/burp/documentation/scanner/auditing
- https://portswigger.net/burp/documentation/desktop/running-scans/webapp-scans/full-crawl-and-audit
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Professional / DAST; masaüstü UI adımları Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B26](ps-b26.md), [B27](ps-b27.md), [PF10](../temeller/ps-pf10.md), [PF03](../temeller/ps-pf03.md)

**Seviye:** orta  
**Edition:** Professional / DAST; masaüstü UI adımları Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Scanner bulgusunu confidence ve karşı kontrollerle değerlendirmek

## Hedef ve ön koşul

[B26 - Audit bütçesini hız doğruluk ve atlanan kapsamla okumak](ps-b26.md) ve [B27 - Authenticated scan içinde kimliği yolu ve token ömrünü korumak](ps-b27.md) sonrasında otomatik issue, yeniden üretilebilir davranış ve gösterilmiş etkiyi farklı kayıtlar olarak tut. Issues tablosu Professional özelliğidir; genel Scanner audit yaklaşımı DAST'ta da kullanılır. Bu derste gerçek bulgu, scan çıktısı veya kullanıcıya ait kanıt yoktur.

## Üç etiket birbirini kanıtlamaz

Professional issue tablosu severity ve confidence alanlarını ayırır; confidence Tentative/Firm/Certain, severity High/Medium/Low/Information olabilir. Task kaynağı, insertion point, request/response ve varsa Path to issue inceleme bağlamını sağlar. Elle yeniden sınıflandırma veya false-positive işaretleme mümkündür. [Issues](https://portswigger.net/burp/documentation/desktop/running-scans/results/issues).

Bu etiketleri öğretim kaydında üç soruya ayırırız: araç ne algıladı, bağımsız kontrol ne gösterdi, hangi güvenlik sınırı etkilendi? “Certain” aracın güven ölçüsüdür; belirli programın rapor kabulü veya iş etkisi üzerinde otomatik hüküm değildir. Severity'yi elle yükseltmek de yeni kanıt yaratmaz. Kaynak/yorum ve gerekçe korunursa değerlendirme sonradan anlaşılır.

## Özgün yanlış pozitif senaryosu

Eğitim uygulamasında A kullanıcısı için `/training/document/42` sayfası seçilsin. Anonim yanıt da 200 dönüyor; scanner erişim kontrolü adayı üretmiş olsun. Üç olasılık var: özel belge gerçekten açılmıştır, herkese açık açıklama sayfası gelmiştir veya login ekranı 200 ile sunulmuştur. Aynı durum kodu bu üç davranışı ayıramaz.

| Kontrol | İçerik beklentisi | Ne öğrenilir |
|---|---|---|
| Geçerli A, A belgesi | Belgenin özel alanı | Başarılı temel işlev |
| Anonim, aynı ID | Login/genel sayfa veya özel alan | Auth sınırı |
| Geçerli B, A belgesi | Ret veya yetkili paylaşım | Nesne/rol kuralı |
| Olmayan belge | Tanımlı yokluk yanıtı | Ortak şablon kontrolü |

Sadece uzunluk veya “document” kelimesi karşılaştırması ortak şablona takılabilir. Özel alanı sentetik bir ayırıcı değerle tanımlamak ve iş kuralındaki paylaşımı açıklamak daha güçlüdür. Bu bir canlı erişim denemesi değil, analiz modeli olarak verilmiştir.

## Statik yol ile çalışma anı kanıtı

Scanner JavaScript'te statik ve dinamik analiz kullanır. Yalnız statik yoldan gelen issue daha düşük confidence alabilir; dinamik testte yolun tetiklenmemesi de her koşulda ulaşılamaz olduğunu kanıtlamaz. [JavaScript analysis](https://portswigger.net/burp/documentation/scanner/auditing#javascript-analysis-phase).

Özgün karşıörnekte riskli sink yalnız “önizleme açık” ayarıyla çalışıyor. Testte önizleme kapalıysa yürütülmemesi savunma garantisi değildir. Diğer yandan statik bağlantı hayali veya koşulla engellenmişse çalıştırılabilir etki göstermeden kesin zafiyet demek erkendir. Gerekli state, girdi kaynağı ve sink davranışı ayrı yazılır.

## AI azaltması da koşullu bir filtredir

Professional BAC false-positive reduction, authenticated ve unauthenticated crawl içeren scan'ler için sunulur; AI credit davranışı taramanın durması veya AI olmadan devam etmesi şeklinde seçilebilir. [AI scan enhancements](https://portswigger.net/burp/documentation/desktop/running-scans/webapp-scans/full-crawl-and-audit#step-2-configure-ai-scan-enhancements-optional). Filtrenin etkinliği ve hangi aşamada kredi bittiği kaydedilmeden iki scan sonucu eşdeğer kabul edilmez.

Bu özellik iş kuralını bizim adımıza tanımlamaz. Bir belgenin bilerek paylaşılmış olması teknik erişimle aynı veri görünümünü üretebilir. Raporlama kararı, hedefin beklenen yetkilendirme kuralını ve izinli minimum etki gösterimini gerektirir.

<details><summary>Çözümlü üç alıştırma</summary>

1. Anonim 200 geldi. Auth bypass kesin mi? Hayır; yanıtın özel veri ve iş kuralıyla ilişkisi gerekir.
2. Confidence elle Certain yapıldı. Kanıt güçlendi mi? Hayır; yalnız etiket değişti. Yeni kontrol ve sonucu ayrı kaydedilmelidir.
3. Tabloya yanlış tenant ve expired session satırları ekle. Bunlar beklenen ret ve bağlam kontrolüdür; yanlış kimlikle başarıyı gerçek yetki aşımı sanmayı önler.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde kamu belge gövdeleri okunarak özgün eğitim sentezi yazıldı. Burp açılmadı; tarama, login, health check veya OAST etkileşimi çalıştırılmadı. Örnekler tasarım ve açıklama amaçlıdır. Yerel ürün sürümü, lisans ve kullanıcı öğrenme durumu bilinmiyor.

- [Issues](https://portswigger.net/burp/documentation/desktop/running-scans/results/issues)
- [Auditing](https://portswigger.net/burp/documentation/scanner/auditing)
- [Running a full crawl and audit](https://portswigger.net/burp/documentation/desktop/running-scans/webapp-scans/full-crawl-and-audit)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/running-scans/results/issues)
- [portswigger.net](https://portswigger.net/burp/documentation/scanner/auditing)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/running-scans/webapp-scans/full-crawl-and-audit)
