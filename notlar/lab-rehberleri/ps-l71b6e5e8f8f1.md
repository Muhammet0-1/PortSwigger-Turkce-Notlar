---
id: ps-l71b6e5e8f8f1
title: İki Ekranlı İşlemde Tıklama Sırası ve Son Durum
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A18-02
kaynaklar:
- https://portswigger.net/web-security/clickjacking/lab-multistep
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

# İki Ekranlı İşlemde Tıklama Sırası ve Son Durum

## Lab kartı ve öğrenme hedefi

**Resmî başlık:** Multistep clickjacking  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/clickjacking/lab-multistep)  
**Ön koşul:** [A18-02 - Önceden Doldurulan Form Sandbox ve Çok Adımlı Tıklama](../academy/ps-a18-02.md)

İlk eylem, onay ekranı ve kalıcı sonuç arasındaki sıralı geçişleri ayrı doğrulamak. Önce A18-01'in beş halkalı kanıt tablosunu kendi cümlelerinle kur. Bu rehber, çözüme bakmadan hangi gözlemin neyi destekleyeceğini seçmeye yardım eder; lab instance sonucu sunmaz. Resmî hedef, ilk hesap silme düğmesi ve sonraki onay kontrolünün iki ayrı yanıltıcı tıklamayla tetiklenmesi ve hedef eğitim hesabının silinmesidir. İlk ekran geçişi kalıcı silme sonucu değildir.

## Başlamadan cevapla

1. İlk tıklama hangi duruma geçiriyor?
2. İkinci kontrolün konumu ilk ekrandan çıkarılabilir mi?
3. Onay ekranının bulunması tek başına güvenilir kullanıcı niyeti gösterir mi?

## Çalışma kaydı

Tek bir deneyde hesap, browser sürümü, viewport, zoom, frame koşulu ve beklenen son durumu yaz. Baseline normal uygulama akışıdır. Değiştirdiğin tek koşulu ayrı satıra koy; ekran görüntüsüyle sunucudaki son durumu aynı kanıt sayma. Gerçek credential veya kişisel değeri notta saklama.

Burp history, gönderilen isteğin incelenmesine yardımcı olabilir; geometrik olay hedefini browser belirler. Community/Professional ayrımı B44'te açıklanır. Burada Burp veya browser otomasyonu çalıştırılmadı. Labın kamu açıklamasında Chrome belirtilir; bu kayıt diğer tarayıcıların sonucu değildir.

## Artan ipuçları

> **Tip:** İpucu 1
> Akışı başlangıç, onay bekliyor ve tamamlandı olarak çiz.

> **Tip:** İpucu 2
> Her ekranda olay hedefinin konumunu yeniden düşün.

> **Tip:** İpucu 3
> İki yanıltıcı açıklamanın doğru sırada iki farklı kontrolle eşleşmesi gerekiyor.

## Kısa alıştırma

İlk tıklama başarılı, ikinci tıklama boş alana gitti. Hangi iddia desteklenir?

Cevabı kendi gerekçenle yazdıktan sonra ayrı çözüme bak: [Açıklamalı çözüm ve cevap](../kaynak-cozumleri/ps-s71b6e5e8f8f1.md). Kontrolün başarısız olması hipotezi otomatik doğrulamaz; önce hangi halkada durduğunu belirle.

## İlerleme sınırı

Kamu giriş ve çözüm metni okundu. Rehber hazırlandı. Canlı lab doğrulanmadı, kullanıcı öğrenmesi ve Academy hesap durumu bilinmiyor. Bu üç durum aynı ilerleme alanı değildir. Gerçek bir sistemde eylem gerçekleştirmek için bu not yetki oluşturmaz.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/clickjacking/lab-multistep)
