---
id: ps-ldf9e9777f9b5
title: URL ile Hazırlanan Form Değeri ve Yanıltıcı Onay
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A18-02
kaynaklar:
- https://portswigger.net/web-security/clickjacking/lab-prefilled-form-input
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A18-02](../academy/ps-a18-02.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# URL ile Hazırlanan Form Değeri ve Yanıltıcı Onay

## Lab kartı ve öğrenme hedefi

**Resmî başlık:** Clickjacking with form input data prefilled from a URL parameter  
**Zorluk:** APPRENTICE  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/clickjacking/lab-prefilled-form-input)  
**Ön koşul:** [A18-02 - Önceden Doldurulan Form Sandbox ve Çok Adımlı Tıklama](../academy/ps-a18-02.md)

Değerin URL ile hazırlanması, formda görünmesi ve onayla saklanması aşamalarını ayırmak. Önce A18-01'in beş halkalı kanıt tablosunu kendi cümlelerinle kur. Bu rehber, çözüme bakmadan hangi gözlemin neyi destekleyeceğini seçmeye yardım eder; lab instance sonucu sunmaz.

## Başlamadan cevapla

1. Ön doldurulan değer hangi kaynaktan geliyor?
2. Form açılması veri değişikliğini tek başına yapıyor mu?
3. Aynı e-posta marker'ının önceden kullanılması sonucu etkiler mi?

## Çalışma kaydı

Tek bir deneyde hesap, browser sürümü, viewport, zoom, frame koşulu ve beklenen son durumu yaz. Baseline normal uygulama akışıdır. Değiştirdiğin tek koşulu ayrı satıra koy; ekran görüntüsüyle sunucudaki son durumu aynı kanıt sayma. Gerçek credential veya kişisel değeri notta saklama.

Burp history, gönderilen isteğin incelenmesine yardımcı olabilir; geometrik olay hedefini browser belirler. Community/Professional ayrımı B44'te açıklanır. Burada Burp veya browser otomasyonu çalıştırılmadı. Labın kamu açıklamasında Chrome belirtilir; bu kayıt diğer tarayıcıların sonucu değildir.

## Artan ipuçları

> **Tip:** İpucu 1
> Normal formun alanlarıyla URL'yi karşılaştır.

> **Tip:** İpucu 2
> Veri hazırlama ile gönderim olayını ayrı adımlar olarak çiz.

> **Tip:** İpucu 3
> Kullanıcının gördüğü onay ile gerçek submit kontrolünün ilişkisine bak.

## Kısa alıştırma

Öneri alanında reader@example.test görünüyor, fakat kayıt eski. Hangi iki sonraki halka araştırılır?

Cevabı kendi gerekçenle yazdıktan sonra ayrı çözüme bak: [Açıklamalı çözüm ve cevap](../kaynak-cozumleri/ps-sdf9e9777f9b5.md). Kontrolün başarısız olması hipotezi otomatik doğrulamaz; önce hangi halkada durduğunu belirle.

## İlerleme sınırı

Kamu giriş ve çözüm metni okundu. Rehber hazırlandı. Canlı lab doğrulanmadı, kullanıcı öğrenmesi ve Academy hesap durumu bilinmiyor. Bu üç durum aynı ilerleme alanı değildir. Gerçek bir sistemde eylem gerçekleştirmek için bu not yetki oluşturmaz.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/clickjacking/lab-prefilled-form-input)
