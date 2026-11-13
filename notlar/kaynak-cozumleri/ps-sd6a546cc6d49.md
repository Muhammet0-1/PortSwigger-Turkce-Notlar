---
id: ps-sd6a546cc6d49
title: Yüklemede Doğrulama Öncesi Yayın Yarışı Çözümü
tur: kaynak açıklaması
seviye: expert
on_kosullar:
- A08-04
- A09-01
- A09-03
kaynaklar:
- https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-race-condition
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A08-04](../academy/ps-a08-04.md), [A09-01](../academy/ps-a09-01.md), [A09-03](../academy/ps-a09-03.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab yok  

# Yüklemede Doğrulama Öncesi Yayın Yarışı Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-race-condition) bu anlatımın kaynağıdır. **EXPERT** seviyesindeki labın HTML açıklaması ve Solution bölümü okundu; canlı lab başlatılmadı. İngilizce başlık alias olarak korundu. Kaynaktaki credential ve secret değerleri kasaya alınmadı.

## Mekanizma ve korunacak ilişki

Kaynak hint kodu, geçici yüklemeyi doğrudan erişilebilir avatar dizinine taşır; virüs ve tür kontrollerini bundan sonra çalıştırır; başarısız dosyayı en sonda siler. Böylece ret kararı doğru olsa bile karar verilmeden önce GET rotası nesneyi çalıştırabilir. Yarışın kökü tarayıcının zayıflığı değil, doğrulanmamış sürümün erken yayımlanmasıdır.

## Kamu çözümünün açıklamalı akışı

1. Kamu çözümü normal avatar GET yolunu ve görüntü dışı dosyanın sonunda reddedildiğini gözlemler; bu, kısa ara durumu tek başına göstermez.

2. Kaynak çözüm, upload POST'u ile aynı dosyanın GET isteğini zaman olarak üst üste bindirmeyi anlatır. Geniş lab penceresinde iki Repeater isteği de mümkün görülür.

3. Daha dar pencereyi öğretmek için kaynak Turbo Intruder'da tek POST ile birden çok GET'i bir gate üzerinden eşzamanlı gönderen bir şablon sunar. Tam script kasaya kopyalanmaz ve çalıştırılmaz.

4. Bazı GET yanıtlarının silmeden önce yorumlayıcı çıktısını taşıması kaynakta yarış başarısıdır. Lab değeri banner'a teslim edilir; burada sonuç üretilmedi.

Akış, kamu kaynağındaki mekanizmanın açıklamasıdır; çalıştırılmış bir exploit, HTTP kaydı veya başarı beyanı değildir. Tam payload ve otomasyon kodları kasaya kopyalanmaz.

## Pozitif kontrol ret kontrolü ve alternatifler

Pozitif kontrol, doğrulanmış yeni sürümün atomik publish sonrasında okunmasıdır. Ret kontrolünde doğrulanmamış sürüm GET ile hiçbir anda görünmemeli, mevcut güvenli sürüm korunmalı ve yalnız aday nesne silinmelidir. İstek sayısı veya 200 oranı yerine nesne kimliği, sürüm, publish commit zamanı ve GET'in okuduğu sürüm kaydedilir. Yük testi yapılmadan deterministik bir state-machine fixture ile ara durum erişimi sınanabilir.

Yalnız başarılı yanıtı seçmek veya başarısız denemeleri silmek kanıtı bozar. Normal kullanımın çalışması, yasak girdinin reddedilmesi ve ret sonrasında erişilebilir kalıcı nesne bulunmaması birlikte değerlendirilir. Yanıt kodu, mesaj, saklama sonucu, yayın davranışı ve yorumlayıcı davranışı ayrı alanlardır.

## Düzeltme ve tekrar sınama

Baytları web erişimi olmayan benzersiz karantina nesnesine yaz; tüm taramaları aynı immutable sürüm üzerinde bitir; yalnız başarılı sonuç için atomik metadata/pointer değişimiyle yayımla. GET sadece `published` durumunu okuyabilsin. Ret, aday sürümü temizler ama önceki yayımlanmış sürümü etkilemez. URL'den içe aktarılan dosyalarda da rastgele geçici ad tek başına yeterli değildir; yayın kapısı aynı kalır.

Düzeltme sonrasında aynı nesne ve aynı sürüm üzerinde karar verildiği gösterilir. Başka bir hata mesajı görmek veya uzantıyı değiştirmek tek başına yeterli değildir. Yerel ders/fixture sonuçları bu labın PHP, Apache, dosya sistemi veya ağ runtime'ını doğrulamaz.

## Alıştırmanın gerekçeli cevabı

Her yükleme immutable bir candidate-version üretir. GET, yalnız current-published pointer'ın gösterdiği sürümü okur. Tarama başarıyla bitince transaction/compare-and-swap ile pointer yeni sürüme döner; o ana kadar eski güvenli sürüm görünür. Ret durumunda yalnız candidate silinir ve pointer değişmez. Böylece doğrulanmamış baytlar hiçbir anda yayın rotasına girmez.

## Tamamlanma ve araç koşulu

Kamu labı, güçlü içerik kontrolünün dosya önce herkese açık dizine taşındığı için yarış penceresini kapatamadığı bir işleme sırası gösterir. Tamamlanma koşulu `/home/<LAB_IDENTIFIER>/secret` değerini lab içinde elde edip banner'a teslim etmektir. Bu çalışmada eşzamanlı istek, Turbo Intruder veya canlı lab kullanılmaz.

Kaynak Proxy, HTTP history ve Repeater kullanımını tarif eder; kurulu ürün sürümü ve edition bu görevde gözlenmedi. Kaynak, geniş yarış penceresinde iki Repeater isteğinin elle gönderilebildiğini ve daha dar pencereyi öğretmek için Turbo Intruder gate yaklaşımını belirtir. Ayrıca elle kurulan ham GET isteğinin CRLF ile doğru sonlandırılması ve Python çok satırlı metin girintisinin korunması gerektiğini hatırlatır. Extension kurulmadı; eşzamanlı istek veya otomasyon çalıştırılmadı.

İlgili dersler: [A08-04 - Yüklemede Karantina Yayınlama ve Yarış Sınırı](../academy/ps-a08-04.md) · [A09-01 - Yarış Durumunda Ortak Durum ve Atomik Karar](../academy/ps-a09-01.md) · [A09-03 - Uç Nokta Sayısı Session Kilidi ve Ara Nesne Durumunu Ayırmak](../academy/ps-a09-03.md)

## Araç ve okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Lab başlatma, giriş, dosya yükleme, payload üretme, dosya okuma, secret teslimi veya ağ otomasyonu yapılmadı. Kullanıcının öğrenmesi ve Academy hesabı bilinmiyor. Community solutions/Intigriti medyası izlenmedi; promosyon bağlantısı öğretim kanıtı sayılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-race-condition)
