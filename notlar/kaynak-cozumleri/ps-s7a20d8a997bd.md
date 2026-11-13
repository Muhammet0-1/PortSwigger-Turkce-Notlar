---
id: ps-s7a20d8a997bd
title: Beklenmeyen PHP Sınıfı ve Destructor Dosya Sinki Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A21-03
- PF10
kaynaklar:
- https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-arbitrary-object-injection-in-php
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A21-03](../academy/ps-a21-03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Beklenmeyen PHP Sınıfı ve Destructor Dosya Sinki Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-arbitrary-object-injection-in-php) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Açığa çıkmış kaynakta CustomTemplate destructorı lock_file_path alanını dosya kaldırma API’sine iletir. Beklenen session sınıfı yerine bu sınıf yüklendiğinde farklı davranış oluşur.

## Kamu çözümünün açıklamalı akışı

1. Kaynak çözüm sayfada referans verilen sınıf dosyasının editör yedeğinden gövdesini okur; bu bilgi ifşası zincir kurmayı sağlar.
2. CustomTemplate sınıfındaki __destruct çağrısından unlink sinkine giden alan izi çıkarılır.
3. Doğru sınıf/alan/uzunluk yapısındaki aday nesne session taşımasına yerleştirilir; destructor etkisi HTTP hata görünümünden bağımsız değerlendirilir.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal session nesnesi aynı dosya sinkini tetiklemez. Aynı sınıfın etkisiz bir yol alanıyla kurulması hedef dosya etkisinin argümana bağlılığını ayırır.

## Yanlış pozitif ve alternatif açıklamalar

Kaynak dosyayı bulmak tek başına nesne enjeksiyonu değildir; sınıfın runtime’da bulunması ve kancanın çalışması gerekir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Kaynak yedeklerini web kökünden kaldır; dış veriyle keyfî nesne yüklemeyi önle; destructor içinde client kontrollü yola yan etki yapma.

## Yeniden test sınırı

Normal işlev korunurken bu nottaki kaynak akışının güven sınırında kesildiğini ve ikinci sink varsa onun da güvenli kaldığını ayrı kanıtla. Burada gerçek regresyon çalıştırılmadı.

## Alıştırmanın gerekçeli cevabı

Exception neden güvenli ret sayılmaz?

Destructor yaşam döngüsü, uygulamanın son sınıf kontrolünden veya hatasından sonra da yan etki üretebilir.

## Tamamlanma ve araç koşulu

Kaynak hedefi lab dosyasını nesne yaşam döngüsü yoluyla kaldırmaktır.

Burp Inspector/Decoder ve Repeater kaynak yöntemidir; araç çalıştırılmadı.

İlgili dersler: [A21-03 - Uygulama İşlevi Magic Method ve Nesne Enjeksiyonu](../academy/ps-a21-03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Resmî kamu lab açıklaması ve Solution okundu; bağlı dış araç ve medya içerikleri ayrıca incelenmedi. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-arbitrary-object-injection-in-php)
