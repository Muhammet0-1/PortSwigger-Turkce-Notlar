---
id: ps-s54efdc3f3049
title: Rol Seçimi Ara Durumunda Güvenli Varsayılanı Korumak Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A06-03
- AP03
- PF03
kaynaklar:
- https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-flawed-state-machine
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A06-03](../academy/ps-a06-03.md), [AP03](../uygulamalar/ps-ap03.md), [PF03](../temeller/ps-pf03.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab yok  

# Rol Seçimi Ara Durumunda Güvenli Varsayılanı Korumak Çözümü

## Kaynak çözümü ile gözlemi ayır

[Resmî açıklama ve Solution](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-flawed-state-machine) okundu. Aşağıdaki anlatım özgün bir öğretim sentezidir; başarılı canlı lab kaydı değildir. [Spoilersız rehbere dön](../lab-rehberleri/ps-l54efdc3f3049.md).

## Kaynak akışı

Public çözüm normal login sonrası rol seçimi sayfasını gözler. Bu sayfadan admin’e doğrudan gitme girişimi önce başarısız olur. Yeni akışta login isteği iletilirken rol seçimi sayfasına giden istek düşürülünce kaynak, rolün ayrıcalıklı varsayılana kaldığını belirtir. Resmî son koşul belirtilen eğitim kullanıcısını admin panelinden silmektir. Burada login veya kullanıcı silme yapılmadı.

## Kök neden ve güven sınırı

Ara isteğin varlığı durum üzerinde etkili olabilir. “Kullanıcı hep bu ekranı yükler” varsayımı, tamamlanmamış akışta yanlış başlangıç rolünü görünmez kılar. İlk başarısız deneme bu yüzden gereksiz değildir; iki farklı ara durumu ayırır.

## Kontrol ve örnek aktarımı

Özgün durum tablosunda uninitialized, authenticated-but-unassigned ve permitted ayrı tutulur. AP03’te first_factor_verified ve mfa_verified güvenilir fixture olaylarıdır; gerçek login/MFA kırılması değildir. Yetki atanmadan iş eylemi yapılmaması tasarım değişmezidir.

## Başarısızlık teşhisi

Önce aynı normal akışın hâlâ çalıştığını kontrol et. Oturum değişmesi, önceki denemeden kalan durum, yanlış nesne/revizyon veya yapılmamış ara adım farkı açıklayabilir. Seçilen hipoteze göre response içeriği ile gerçek son durumu birlikte değerlendir; başka aktörün sonucu ile kendi aktörünü karıştırma. Kaynak labın özel koşulunu bütün uygulamalar için genelleme.

## Düzeltme ve yeniden test

Eksik rol ve yarım akış en az yetkili ret durumuna düşsün. Her korunan işlem server’ın tamamlanmış durumunu denetlesin; ekran ziyaretine güvenmesin. Yeniden test atlanan, tekrar edilen ve geçersiz sıradaki adımların ayrı sonuçlarını kapsar.

## Alıştırmanın gerekçeli cevabı

Hayır. Ara isteğin yan etkisi olabilir; aynı başlangıçtan farklı olay sırası ayrı bir durum üretir.

İlgili dersler: [A06-03 - Zaman Revizyon ve Alan Kurallarında Karar Bağını Korumak](../academy/ps-a06-03.md) · [AP03 - MFA ve Revizyona Bağlı Onay için Yerel Durum Makineleri](../uygulamalar/ps-ap03.md) · [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md)

**Doğrulama:** Kaynak temelli çözüm hazırlandı. Bu notun labı çalıştırılmadı; satın alma, hesap değiştirme/silme, e-posta gönderme, token/cookie üretimi veya tekrar otomasyonu yapılmadı. AP03/AP06 gibi yerel modellerin sonuçları yalnız kendi dar sözleşmelerine aittir. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-authentication-bypass-via-flawed-state-machine)
