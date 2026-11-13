---
id: ps-b28
title: Recorded login tekrarını ve başarısız authenticated kapsamı teşhis etmek
tur: ders
seviye: orta
on_kosullar:
- B27
- B21
- PF04
kaynaklar:
- https://portswigger.net/burp/documentation/scanner/authenticated-scanning/recorded-login-sequences
- https://portswigger.net/burp/documentation/scanner/authenticated-scanning/recorded-login-best-practice
- https://portswigger.net/burp/documentation/scanner/authenticated-scanning/troubleshooting-recorded-logins
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Professional / DAST; masaüstü UI adımları Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B27](ps-b27.md), [B21](ps-b21.md), [PF04](../temeller/ps-pf04.md)

**Seviye:** orta  
**Edition:** Professional / DAST; masaüstü UI adımları Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Recorded login tekrarını ve başarısız authenticated kapsamı teşhis etmek

## Hedef ve ön koşul

[B27 - Authenticated scan içinde kimliği yolu ve token ömrünü korumak](ps-b27.md) sonrasında kayıt dosyasının varlığı, kaydın replay başarısı ve scan boyunca oturumun korunması arasındaki farkı açıkla. Genel recorded login Professional/DAST'tadır; aşağıdaki status checker ayrıntıları kaynakta **DAST** olarak etiketlidir. Login Recorder kurulmadı veya çalıştırılmadı.

## Kaydın sözleşmesi yalnız giriş akışıdır

Recorded sequence, tarayıcı etkileşimlerini tanımlayan JSON tabanlı bir talimat dizisidir. SSO ve çok aşamalı girişlerde kullanılabilir; login için geçici olarak scope dışı bağlantı izlenebilse de o konumlar crawl/audit kapsamına katılmaz. [Recorded login overview](https://portswigger.net/burp/documentation/scanner/authenticated-scanning/recorded-login-sequences). Bu araç davranışı, kimlik sağlayıcıya trafik için kullanıcı izninin yerine geçmez.

Özgün eğitim akışı: uygulama giriş sayfası → kimlik sağlayıcı → uygulamanın hesap sayfası. Kayıt hesap sayfasında bitmelidir; sonuna logout eklemek iyi bir temizleme adımı değildir, kurulmuş oturumu kapatır. Girişten sonra ürün gezmek de kayıt amacını genişletir. Gereksiz adımları çıkarmak, sonraki arızanın hangi geçişte olduğunu daraltır.

## Desteklenen faktörü tahmin etme

Belge recorded login için browser-powered scanning gerektirir; TOTP MFA ve WebAuthn desteklenir, diğer iki faktör türleri ile CAPTCHA kapsam dışıdır. Platform authentication ayrı ayarlanır. Akışın sonu scan scope içinde olmalıdır. [Sınırlamalar ve kayıt önerileri](https://portswigger.net/burp/documentation/scanner/authenticated-scanning/recorded-login-best-practice).

“MFA var, çalışmaz” kadar “her MFA çalışır” da yanlış genellemedir. Özgün karşıörnekte SMS kodu ile TOTP aynı tek kullanımlık görünümü taşısa da aynı otomasyon desteğini vermez. Kullanıcıdan gerçek secret istemeden faktörün türü, adımlar ve resmi destek koşulu kaydedilebilir. Bu not secret saklayan bir kayıt oluşturmaz.

## Hata zaman çizelgesini oku

Replay başarısızlığı scan'in tamamen başarısız olması anlamına gelmeyebilir; authenticated crawl yapılamadan görev devam edebilir. Event log'daki ilk login hatası da daha sonra düzelmiş olabilir. [Troubleshooting](https://portswigger.net/burp/documentation/scanner/authenticated-scanning/troubleshooting-recorded-logins). Bu nedenle tek bir kırmızı satır veya tamamlandı rozeti yerine olay sırası değerlendirilir.

| Sentetik zaman | Olay | Çıkarım |
|---|---|---|
| 00:01 | İlk login, ağ hatası | Geçici veya kalıcı arıza belirsiz |
| 00:03 | Replay son adıma ulaştı | Adımlar ilerledi; kimlik ayrıca kontrol edilir |
| 00:04 | A hesap sayfası görüldü | Bu anda A için olumlu kanıt |
| 00:20 | Özel sayfa login'e döndü | Kalan audit kapsamı sorgulanır |

Browser başlatma, desteklenmeyen etkileşim ve session expiry farklı kök nedenlerdir. Kaynak browser health check ve replay önerir; bunlar gerçek etkileşim üretebildiğinden burada uygulanmadı. Aynı başarısız adımı daha çok tekrarlamak kök nedeni tek başına çözmez.

## DAST status checker için ayırıcı işaret

DAST status checker istikrarlı bir URL ve yalnız authenticated durumda görünen metin ister. [Status checker önerileri](https://portswigger.net/burp/documentation/scanner/authenticated-scanning/recorded-login-best-practice#status-checker-best-practices). Özgün örnekte herkese açık menüde “Hesabım” yazması yanlış pozitif üretir. Login durumunu sınamak için hesap kimliği ve oturum dışı negatif örnek daha ayırıcıdır; cache aynı eski ekranı döndürüyorsa işaret yine yanıltabilir.

<details><summary>Üç alıştırma ve çözümü</summary>

1. Kayıt logout ile bitti. Scan neden özel sayfa görmeyebilir? Giriş başarıyla kurulup hemen kapatılmıştır; kayıt yalnız girişte sonlanmalıdır.
2. İlk login hatası, sonra başarılı hesap sayfası var. Bütün scan başarısız mı? Hayır; zaman ve sonraki session kaybı incelenir.
3. Anonim, A, B ve cache'ten A sayfası için status beklentisi yaz. Anonim ret, A kabul; B kimlik uyumsuzluğu; cache kaydı belirsiz olmalıdır. Tek “Hesabım” dizgesi bu ayrımları kuramaz.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde kamu belge gövdeleri okunarak özgün eğitim sentezi yazıldı. Burp açılmadı; tarama, login, health check veya OAST etkileşimi çalıştırılmadı. Örnekler tasarım ve açıklama amaçlıdır. Yerel ürün sürümü, lisans ve kullanıcı öğrenme durumu bilinmiyor.

- [Recorded login sequences](https://portswigger.net/burp/documentation/scanner/authenticated-scanning/recorded-login-sequences)
- [Best practice for recording login sequences](https://portswigger.net/burp/documentation/scanner/authenticated-scanning/recorded-login-best-practice)
- [Troubleshooting recorded login sequences](https://portswigger.net/burp/documentation/scanner/authenticated-scanning/troubleshooting-recorded-logins)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/scanner/authenticated-scanning/recorded-login-sequences)
- [portswigger.net](https://portswigger.net/burp/documentation/scanner/authenticated-scanning/recorded-login-best-practice)
- [portswigger.net](https://portswigger.net/burp/documentation/scanner/authenticated-scanning/troubleshooting-recorded-logins)
