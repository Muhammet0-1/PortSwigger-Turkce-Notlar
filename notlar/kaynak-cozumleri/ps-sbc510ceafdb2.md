---
id: ps-sbc510ceafdb2
title: E-posta Kısaltmasında Doğrulanan Değer ile Saklanan Değeri Ayırmak Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A06-02
- A06-05
kaynaklar:
- https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-inconsistent-handling-of-exceptional-input
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A06-02](../academy/ps-a06-02.md), [A06-05](../academy/ps-a06-05.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab yok  

# E-posta Kısaltmasında Doğrulanan Değer ile Saklanan Değeri Ayırmak Çözümü

## Kaynak çözümü ile gözlemi ayır

[Resmî açıklama ve Solution](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-inconsistent-handling-of-exceptional-input) okundu. Aşağıdaki anlatım özgün bir öğretim sentezidir; başarılı canlı lab kaydı değildir. [Spoilersız rehbere dön](../lab-rehberleri/ps-lbc510ceafdb2.md).

## Kaynak akışı

Kaynak çözüm uzun e-posta adresinin doğrulama iletisini lab posta kutusunda alır; hesapta saklanan adresin 255 karaktere kısaltıldığını gözler. Daha sonra domain bileşenlerinin bu kesilme noktasıyla ilişkisi düzenlenince teslim edilen tam adres ile yetki kararında kullanılan son ek ayrışır. Resmî son koşul eğitim admin panelinde belirtilen kullanıcının silinmesidir. Burada adres kaydı veya posta teslimi denenmedi.

## Kök neden ve güven sınırı

Bir parçanın doğruladığı veri ile diğer parçanın kullandığı veri aynı değildir. Bu, yalnız “uzun string kabul edildi” kusuru değil; kısaltmanın kimlik anlamını değiştirmesidir. Kaynak örneği ASCII karakterlerle anlatılır; 255 karakteri her encoding için 255 byte diye genelleme.

## Kontrol ve örnek aktarımı

Özgün modelde tamAdres, saklananAdres ve doğrulamaHedefi ayrı sütunlardır. Görselde kesilmiş metin storage’ın da kesildiğini tek başına kanıtlamaz. Normal kısa adres, sınırdaki adres ve sınırı aşan adresin ret/teslim/politika sonuçları ayrıdır.

## Başarısızlık teşhisi

Önce aynı normal akışın hâlâ çalıştığını kontrol et. Oturum değişmesi, önceki denemeden kalan durum, yanlış nesne/revizyon veya yapılmamış ara adım farkı açıklayabilir. Seçilen hipoteze göre response içeriği ile gerçek son durumu birlikte değerlendir; başka aktörün sonucu ile kendi aktörünü karıştırma. Kaynak labın özel koşulunu bütün uygulamalar için genelleme.

## Düzeltme ve yeniden test

Desteklenen uzunluk ve biçim saklamadan/doğrulamadan önce açıkça denetlenir; kimlik değerini sessizce kısaltma. Teslim hedefiyle doğrulanan kimlik bağı korunur. Yeniden test, uzun adres ret olduğunda hesap/rolün yarım oluşmamasını da kapsar.

## Alıştırmanın gerekçeli cevabı

Hayır. UI elipsi olabilir. Saklanan temsil, doğrulama hedefi ve yetki davranışı arasındaki ilişki ayrıca gerekir.

İlgili dersler: [A06-02 - Girdi Türü Eksiklik ve Alan Sınırlarını Ayırmak](../academy/ps-a06-02.md) · [A06-05 - E-posta Ayrıştırmasında Temsil Teslim ve Kurum Kimliğini Ayırmak](../academy/ps-a06-05.md)

**Doğrulama:** Kaynak temelli çözüm hazırlandı. Bu notun labı çalıştırılmadı; satın alma, hesap değiştirme/silme, e-posta gönderme, token/cookie üretimi veya tekrar otomasyonu yapılmadı. AP03/AP06 gibi yerel modellerin sonuçları yalnız kendi dar sözleşmelerine aittir. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-inconsistent-handling-of-exceptional-input)
