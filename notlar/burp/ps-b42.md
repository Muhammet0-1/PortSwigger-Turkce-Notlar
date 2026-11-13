---
id: ps-b42
title: Prototype pollution kaynak gadget ve sink zincirini ayırmak
tur: ders
seviye: orta
on_kosullar:
- B40
- B41
- PF05
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/dom-invader/prototype-pollution
- https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/prototype-pollution
- https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/attack-types
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community Edition
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B40](ps-b40.md), [B41](ps-b41.md), [PF05](../temeller/ps-pf05.md)

**Seviye:** orta  
**Edition:** Professional ve Community Edition  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Prototype pollution kaynak gadget ve sink zincirini ayırmak

## Hedef ve ön koşul

[B40 - DOM Invader canary akışında kaynak bağlam ve yürütme koşulu](ps-b40.md) ve [B41 - DOM Invader web messages içinde origin source ve sentetik replay](ps-b41.md) sonrasında prototipe yazılabilen alanı, o alanı tüketen kodu ve güvenlik etkisini ayrı kaydet. DOM Invader'ın prototype pollution modu Professional ve Community'de ayrıca etkinleştirilir; burada açılmadı ve gadget taraması çalıştırılmadı. Konu istemci tarafı JavaScript'tir; sunucu tarafı davranışa otomatik genellenmez.

## Üç halka aynı kanıt değildir

DOM Invader URL veya JSON web message kaynaklarını, prototipe eklenen özelliği ve kullanılabilir gadget/sink yollarını incelemeye yardım eder. Test ve gadget tarama adımları farklı amaç taşır. [Kaynak ve gadget](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/prototype-pollution). Bir nesnenin miras aldığı yeni alanı görmek yalnız ilk halkayı doğrulayan bir gözlem olabilir.

Özgün kavramsal örneğimizde ayar nesnesi kendi `renk` alanını taşımıyorsa prototipten mavi değerini buluyor olsun. Bir kaynak bu miras alınan değeri değiştirebiliyor; fakat arayüz yalnız düz metin başlığına yazıyorsa, bu gözlemden script çalıştırma sonucu çıkmaz. Başka kodun aynı alanı URL veya HTML bağlamında tüketmesi ayrı gadget sorusudur. Kaynak→miras alınan alan→tüketen satır→sink zinciri eksiksiz yazılır.

## Gadget bulmak ulaşılabilir kaynak bulmak değildir

Ayarlar kaynak keşfedilmeden de gadget aramaya izin verebilir. Böyle bir sonuç savunma incelemesi için yararlıdır, fakat saldırganın ilgili özelliği denetleyebildiği henüz gösterilmemiştir. [Gadget ayarı](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/prototype-pollution#scan-for-gadgets). Zincirin hangi halkasının araç tarafından varsayıldığı açık tutulmalıdır.

Sentetik çizelgede G1 bir sink'e ulaşıyor, S1 yalnız başka bir nesne ailesini etkiliyor olsun. S1 ve G1'i aynı sayfada bulmak bunların birleştiğini kanıtlamaz. Aynı çalışma bağlamı, yaşam süresi ve alan adı arasında gerçek veri yolu gerekir. Bu düşünce, iki bağımsız sinyali tek doğrulanmış etki gibi sunmayı engeller.

## Tarama bütçesi kaçırılan yolu değiştirebilir

Bir frame'e çok sayıda özellik denemesi yüklemek, bir özelliğin exception üretip sonraki denemeleri kesmesine neden olabilir. Nested tarama kapalıysa iç alanlar dışarıda kalır. Ayrı frame'lerde teknikleri ayırmak etkileşimi azaltabilir. [Performans ve kapsam](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/prototype-pollution#auto-scale-amount-of-properties-per-frame). Daha hızlı bitiş her zaman aynı kapsama denk gelmez.

Özgün örnekte ilk denenen alan kodu durduruyor, ikinci alan ise asıl tüketilen ayar olsun. Tek grup halinde denemede ikinci alan hiç çalışmaz; sonuç “gadget yok” diye okunursa yanlış negatif çıkar. İnceleme notu exception'ı, atlanan koşulu ve profil farkını kaydeder. Burada yeniden tarama yürütülmedi; yalnız bu kontrol gereksinimi tasarlandı.

## Başlık ve yükleme zamanı etkiyi sınırlar

Verify onload son DOM durumunu beklemeyi; CSP ve X-Frame-Options kaldırma seçenekleri farklı test ortamını etkiler. [Yükleme ve başlık ayarları](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/prototype-pollution#verify-onload). Özgün başlıklar kaldırılmışken gözlenen zincir, başlıklar dururken aynı sonuca ulaşıldığı iddiasına dönüştürülemez. Yükleme öncesi geçici alan sonradan temizleniyorsa son kullanıcı akışında etkisi ayrıca belirsizdir.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Prototipe alan yazıldı; XSS kesin mi? Hayır; kullanılabilir gadget, sink ve gerçek koşullarda etki henüz açık.
2. Gadget bulundu ama kaynak yok. Nasıl kaydedilir? Kaynak erişilebilirliği gösterilmemiş gadget adayı olarak; birleşik zincir doğrulanmış sayılmaz.
3. S1/G1 çizelgesine nesne, alan, frame ve zaman sütunlarını ekle. Eşleşmeyen bağlamlar iki sinyali ayırır; aynı sayfada bulunmaları veri yolu yerine geçmez.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Testing for client-side prototype pollution](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/prototype-pollution)
- [Prototype pollution settings](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/prototype-pollution)
- [DOM Invader attack types](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/attack-types)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/prototype-pollution)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/prototype-pollution)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/attack-types)
