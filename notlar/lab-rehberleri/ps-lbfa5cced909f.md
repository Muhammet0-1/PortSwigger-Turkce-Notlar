---
id: ps-lbfa5cced909f
title: CSRF Token ile Korunan Gerçek Formun Tıklama Bağlamı
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A18-01
kaynaklar:
- https://portswigger.net/web-security/clickjacking/lab-basic-csrf-protected
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A18-01](../academy/ps-a18-01.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# CSRF Token ile Korunan Gerçek Formun Tıklama Bağlamı

## Lab kartı ve öğrenme hedefi

**Resmî başlık:** Basic clickjacking with CSRF token protection  
**Zorluk:** APPRENTICE  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/clickjacking/lab-basic-csrf-protected)  
**Ön koşul:** [A18-01 - Clickjacking İçin Görsel Hiza Oturum ve İşlem Kanıtı](../academy/ps-a18-01.md)

İsteğin gerçek formdan gelmesi ile kullanıcının işlemi doğru bağlamda seçmesini ayırmak. Önce A18-01'in beş halkalı kanıt tablosunu kendi cümlelerinle kur. Bu rehber, çözüme bakmadan hangi gözlemin neyi destekleyeceğini seçmeye yardım eder; lab instance sonucu sunmaz. Resmî tamamlanma koşulu, hedef kullanıcının yanıltıcı tıklama sonucunda kendi eğitim hesabını silmesidir. Yalnız iframe açılması veya ilk ekranın görünmesi bu son eylemi kanıtlamaz.

## Başlamadan cevapla

1. Görünen sayfa ile olayı alan kontrol aynı mı?
2. Formun CSRF token'ı hangi soruya cevap verir?
3. Yalnız cursor veya response kodu yerine hangi son durum gerekir?

## Çalışma kaydı

Tek bir deneyde hesap, browser sürümü, viewport, zoom, frame koşulu ve beklenen son durumu yaz. Baseline normal uygulama akışıdır. Değiştirdiğin tek koşulu ayrı satıra koy; ekran görüntüsüyle sunucudaki son durumu aynı kanıt sayma. Gerçek credential veya kişisel değeri notta saklama.

Burp history, gönderilen isteğin incelenmesine yardımcı olabilir; geometrik olay hedefini browser belirler. Community/Professional ayrımı B44'te açıklanır. Burada Burp veya browser otomasyonu çalıştırılmadı. Labın kamu açıklamasında Chrome belirtilir; bu kayıt diğer tarayıcıların sonucu değildir.

## Artan ipuçları

> **Tip:** İpucu 1
> Önce hesabın normal ekranını ve eylemini tarif et.

> **Tip:** İpucu 2
> Uygulamanın kendi formunun başka bir belge içinde açılması mümkün mü?

> **Tip:** İpucu 3
> Olay hedefi ile kullanıcının gördüğü açıklamayı ayrı incele.

## Kısa alıştırma

Form token'ı her seferinde değişiyor ama gerçek form frame içinde çalışıyor. Bu token yenilenmesi tek başına hangi eksik kanıtı tamamlamaz?

Cevabı kendi gerekçenle yazdıktan sonra ayrı çözüme bak: [Açıklamalı çözüm ve cevap](../kaynak-cozumleri/ps-sbfa5cced909f.md). Kontrolün başarısız olması hipotezi otomatik doğrulamaz; önce hangi halkada durduğunu belirle.

## İlerleme sınırı

Kamu giriş ve çözüm metni okundu. Rehber hazırlandı. Canlı lab doğrulanmadı, kullanıcı öğrenmesi ve Academy hesap durumu bilinmiyor. Bu üç durum aynı ilerleme alanı değildir. Gerçek bir sistemde eylem gerçekleştirmek için bu not yetki oluşturmaz.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/clickjacking/lab-basic-csrf-protected)
