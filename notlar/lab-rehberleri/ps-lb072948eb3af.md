---
id: ps-lb072948eb3af
title: Tıklama Olayından DOM Yorumlamasına Giden Zincir
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A18-02
kaynaklar:
- https://portswigger.net/web-security/clickjacking/lab-exploiting-to-trigger-dom-based-xss
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A18-02](../academy/ps-a18-02.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Tıklama Olayından DOM Yorumlamasına Giden Zincir

## Lab kartı ve öğrenme hedefi

**Resmî başlık:** Exploiting clickjacking vulnerability to trigger DOM-based XSS  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/clickjacking/lab-exploiting-to-trigger-dom-based-xss)  
**Ön koşul:** [A18-02 - Önceden Doldurulan Form Sandbox ve Çok Adımlı Tıklama](../academy/ps-a18-02.md)

Tıklama olayını veriyi yorumlayan DOM sink'inden ayırarak iki kusurun birleşimini açıklamak. Önce A18-01'in beş halkalı kanıt tablosunu kendi cümlelerinle kur. Bu rehber, çözüme bakmadan hangi gözlemin neyi destekleyeceğini seçmeye yardım eder; lab instance sonucu sunmaz. Resmî son koşul, hedef kullanıcının yanıltıcı tıklamasıyla `print()` işlevinin çağrılmasıdır. DOM içinde bir elementin oluşması bu işlevin çağrıldığını tek başına göstermez.

## Başlamadan cevapla

1. URL girdisi hangi olaydan sonra DOM'a ulaşıyor?
2. Element oluşması ile script yürütülmesi farklı mı?
3. Labın istediği gözlenebilir çıktı neyi kanıtlar, neyi kanıtlamaz?

## Çalışma kaydı

Tek bir deneyde hesap, browser sürümü, viewport, zoom, frame koşulu ve beklenen son durumu yaz. Baseline normal uygulama akışıdır. Değiştirdiğin tek koşulu ayrı satıra koy; ekran görüntüsüyle sunucudaki son durumu aynı kanıt sayma. Gerçek credential veya kişisel değeri notta saklama.

Burp history, gönderilen isteğin incelenmesine yardımcı olabilir; geometrik olay hedefini browser belirler. Community/Professional ayrımı B44'te açıklanır. Burada Burp veya browser otomasyonu çalıştırılmadı. Labın kamu açıklamasında Chrome belirtilir; bu kayıt diğer tarayıcıların sonucu değildir.

## Artan ipuçları

> **Tip:** İpucu 1
> Geri bildirim formunun normal olay sırasını çiz.

> **Tip:** İpucu 2
> Girdiyi taşıyan URL ile sonucu oluşturan DOM noktasını ayrı incele.

> **Tip:** İpucu 3
> Yalnız bu labın belirlediği zararsız yürütme göstergesi yeterlidir.

## Kısa alıştırma

Frame policy düzeldi, fakat top-level sayfada aynı DOM sink hâlâ yorumluyor. Hangi kusur kalmış olabilir?

Cevabı kendi gerekçenle yazdıktan sonra ayrı çözüme bak: [Açıklamalı çözüm ve cevap](../kaynak-cozumleri/ps-sb072948eb3af.md). Kontrolün başarısız olması hipotezi otomatik doğrulamaz; önce hangi halkada durduğunu belirle.

## İlerleme sınırı

Kamu giriş ve çözüm metni okundu. Rehber hazırlandı. Canlı lab doğrulanmadı, kullanıcı öğrenmesi ve Academy hesap durumu bilinmiyor. Bu üç durum aynı ilerleme alanı değildir. Gerçek bir sistemde eylem gerçekleştirmek için bu not yetki oluşturmaz.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/clickjacking/lab-exploiting-to-trigger-dom-based-xss)
