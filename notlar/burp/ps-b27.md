---
id: ps-b27
title: Authenticated scan içinde kimliği yolu ve token ömrünü korumak
tur: ders
seviye: orta
on_kosullar:
- B24
- B18
- B21
- PF03
kaynaklar:
- https://portswigger.net/burp/documentation/scanner/authenticated-scanning
- https://portswigger.net/burp/documentation/scanner/auditing
- https://portswigger.net/burp/documentation/scanner/crawling
- https://portswigger.net/burp/documentation/scanner/scan-configurations/crawl-settings
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Professional / DAST; masaüstü UI adımları Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B24](ps-b24.md), [B18](ps-b18.md), [B21](ps-b21.md), [PF03](../temeller/ps-pf03.md)

**Seviye:** orta  
**Edition:** Professional / DAST; masaüstü UI adımları Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Authenticated scan içinde kimliği yolu ve token ömrünü korumak

## Hedef ve ön koşul

[B24 - Stateful crawl ile URL listesinden gezinme grafiğine geçmek](ps-b24.md), [B18 - Cookie jar ile hesap ve oturum bağlamını korumak](ps-b18.md) ve [B21 - Session validity ve güvenilir oturum yenileme](ps-b21.md) sonrasında giriş yapabilmenin tek başına yetkili alanın audit edildiği anlamına gelmediğini açıkla. Professional/DAST authenticated scanning belgeleri kullanıldı. Kullanıcı hesabı veya kaydı alınmadı; A/B etiketleri tamamen sentetiktir.

## Giriş mekanizmasını açık seç

Scanner temel username/password çifti veya recorded login sequence kullanabilir. İkisi birlikte verilirse recorded sequence önceliklidir, girilen çift dikkate alınmaz. [Authenticated scanning](https://portswigger.net/burp/documentation/scanner/authenticated-scanning). Bu seçim platform authentication ile uygulama session'ını da birbirine karıştırmamalıdır; bunlar farklı güven katmanlarıdır.

Özgün modelde A okuyucu, B düzenleyicidir. Test taslağı A için yapılmışken recorded sequence B'ye giriyorsa tüm kontroller geçerli bir session taşısa da yanlış rolü ölçer. “Login successful” satırının yanında beklenen kullanıcı, rol, tenant ve kontrol edilen veri alanı gerekir. Başka bir deyişle kimlik doğrulama başarısı ile test bağlamı doğruluğu iki ayrı koşuldur.

## Oturum koruma önceki yolu kullanır

Crawl-driven audit keşfedilen yolu yeniden kullanarak taze session/CSRF değerleri edinir; tek kullanımlık token daha çok önceki adımı gerektirebilir. Geçersiz session algılanırsa tamamlanan kontrollerin checkpoint'ine dönülebilir. [Automatic session handling](https://portswigger.net/burp/documentation/scanner/auditing#automatic-session-handling).

```text
A ile login -> GET /training/edit -> token T1
POST /training/save (A,T1) -> token tüketildi
Sonraki deney -> yeni edit yanıtından T2 gerekir
```

Bu öğretim akışında T1'i tekrar etmek expiry hatası üretir; bu hata save işlevindeki güvenlik kontrollerini değerlendirmez. Yeni token edinirken B cookie'sinin taşınması da ayrı bir hata yaratır. Token tazeliği, token-session bağı ve test rolü birlikte korunur. Kaynak otomasyonu açıklasa da belirli uygulamanın başarıyla ele alındığı sonucunu ancak gözlenen yol ve son yanıt destekleyebilir.

## Crawl seçenekleri beklenenden farklı hesaplar açabilir

Normal crawl önce unauthenticated alanı, sonra verilen kimlikleri ele alabilir; self-registration davranışı ayrıca vardır. Fastest bu modelin istisnalarını taşır. [Crawling authentication](https://portswigger.net/burp/documentation/scanner/crawling#application-login-credentials). Bu nedenle yalnız “login verdim” ifadesi ziyaret edilen rollerin yeterli envanteri değildir.

Authenticated-only seçilip credential verilmezse kaynak unauthenticated crawl yapıldığını belirtir. Recorded login kullanıldığında Testing login functions ayarları uygulanmaz. [Login behavior](https://portswigger.net/burp/documentation/scanner/scan-configurations/crawl-settings#login-behavior). Yanlış ayar iki yönde yanıltır: özel içerik hiç görülmeyebilir veya beklenmeyen giriş davranışı oluşabilir. Kullanılmayan alanı doldurmak davranışın değiştiğini kanıtlamaz.

## Sentetik kapsam matrisi

| Bağlam | Beklenen görünürlük | Ayrı kontrol |
|---|---|---|
| Anonim | Tanıtım | Hesap verisi görünmez |
| A okuyucu | A verisi | B'ye ait nesne reddedilir |
| B düzenleyici | B düzenleme | A'nın rolüne genellenmez |
| A süresi dolmuş | Login veya açık ret | Yetkili alan tarandı sayılmaz |

Bu matriste özel içerik örneği görülmeden “authenticated audit kapsamı tamam” demek erkendir. Taramanın tamamlanması, bütün rol/tenant kombinasyonlarının denendiği anlamına gelmez. İş mantığının nesne sahipliği gibi kuralları ayrıca elle modellenir; Scanner’ın rol seçimi bir yetkilendirme ispatı değildir.

<details><summary>Üç görev ve açıklamalı çözüm</summary>

1. A parolası ile B recorded sequence birlikte var. Hangi veri esas alınır? Kaynak recorded sequence'in kullanıldığını söyler; A varsayımı hatalıdır.
2. Tek kullanımlık T1 ikinci istekte reddedildi. Savunma başarısı mı? Önce deneyin geçerli session/token ile işleme ulaştığı kanıtlanmalıdır.
3. Matrise oturum son kullanımı ve son erişilen özel sayfa sütunları ekle. A login başarılı ama edit sayfası hiç görülmemişse kapsamı eksik işaretle; sonuç sayısını başarı ölçüsü yapma.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde kamu belge gövdeleri okunarak özgün eğitim sentezi yazıldı. Burp açılmadı; tarama, login, health check veya OAST etkileşimi çalıştırılmadı. Örnekler tasarım ve açıklama amaçlıdır. Yerel ürün sürümü, lisans ve kullanıcı öğrenme durumu bilinmiyor.

- [Authenticated scanning](https://portswigger.net/burp/documentation/scanner/authenticated-scanning)
- [Auditing](https://portswigger.net/burp/documentation/scanner/auditing)
- [Crawling](https://portswigger.net/burp/documentation/scanner/crawling)
- [Crawl settings](https://portswigger.net/burp/documentation/scanner/scan-configurations/crawl-settings)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/scanner/authenticated-scanning)
- [portswigger.net](https://portswigger.net/burp/documentation/scanner/auditing)
- [portswigger.net](https://portswigger.net/burp/documentation/scanner/crawling)
- [portswigger.net](https://portswigger.net/burp/documentation/scanner/scan-configurations/crawl-settings)
