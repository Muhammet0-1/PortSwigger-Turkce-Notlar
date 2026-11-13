---
id: ps-sff0eff35e142
title: Uzantı Kara Listesi ve Apache Yapılandırma Dosyası Sınırı Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A08-02
- A08-01
kaynaklar:
- https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-extension-blacklist-bypass
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A08-02](../academy/ps-a08-02.md), [A08-01](../academy/ps-a08-01.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab yok  

# Uzantı Kara Listesi ve Apache Yapılandırma Dosyası Sınırı Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-extension-blacklist-bypass) bu anlatımın kaynağıdır. **PRACTITIONER** seviyesindeki labın HTML açıklaması ve Solution bölümü okundu; canlı lab başlatılmadı. İngilizce başlık alias olarak korundu. Kaynaktaki credential ve secret değerleri kasaya alınmadı.

## Mekanizma ve korunacak ilişki

Kaynak senaryosu `.php` uzantısını engellerken `.htaccess` dosyasına izin verir. Labın açıklanan Apache/mod_php yapılandırmasında, dizin düzeyi bir `AddType` kuralı keyfi bir uzantının PHP işleyicisine ulaşmasına yol açar. Bu, yalnız uzantı kontrolü değil yapılandırma yazma yetkisidir. Ancak `.htaccess` yalnız `AllowOverride` veya `AllowOverrideList` izin verirse etkilidir; `AddType` davranışı da modül ve sürüm bağlamına bağlıdır.

## Kamu çözümünün açıklamalı akışı

1. Kamu çözümü önce normal avatar akışını ve `.php` reddini gözlemler; yanıt başlıkları Apache ailesi için bir ipucu sağlar.

2. Kaynak daha sonra multipart dosya adını `.htaccess` yapıp içeriğe labın mod_php bağlamında keyfi bir uzantıyı PHP türüne eşleyen dizin kuralı koymayı anlatır. Bu kasa kuralı üretmez veya sunucuya göndermez.

3. İkinci yüklemede sunucu tarafı kod, kara listede olmayan yeni uzantıyla gönderilir.

4. Yeni uzantılı dosya yayın URL'sinden istendiğinde lab kaynağı yorumlayıcı çıktısını bekler. Son değer banner'a teslim edilir; burada canlı doğrulama yoktur.

Akış, kamu kaynağındaki mekanizmanın açıklamasıdır; çalıştırılmış bir exploit, HTTP kaydı veya başarı beyanı değildir. Tam payload ve otomasyon kodları kasaya kopyalanmaz.

## Pozitif kontrol ret kontrolü ve alternatifler

Pozitif kontrol normal görüntü yayınını korur. Ret kontrolleri `.htaccess`, `.user.ini`, web.config benzeri platform dosyaları, nokta dosyaları, büyük/küçük harf ve trailing-dot varyantlarını içerir. Apache özelinde override tamamen kapalı mı, upload dizininde handler temizlenmiş mi ve yürütme yetkisi yok mu ayrı doğrulanır. Bir uzantının ham veri olarak dönmesi, başka yapılandırma yolunun bulunmadığını kanıtlamaz.

Yalnız başarılı yanıtı seçmek veya başarısız denemeleri silmek kanıtı bozar. Normal kullanımın çalışması, yasak girdinin reddedilmesi ve ret sonrasında erişilebilir kalıcı nesne bulunmaması birlikte değerlendirilir. Yanıt kodu, mesaj, saklama sonucu, yayın davranışı ve yorumlayıcı davranışı ayrı alanlardır.

## Düzeltme ve tekrar sınama

Kullanıcı dosyalarını web sunucusunun yapılandırma veya uygulama kökünden çıkar. İstemci adlarını kullanma, nokta dosyalarını ve platforma özgü yapılandırma adlarını reddet, override yetkisini kapat ve upload dizininde hiçbir server-side handler çalıştırma. Dosyaları ayrı bir indirme servisi/hostname üzerinden sabit güvenli başlıklarla sun. Düzeltmeyi hem config dosyası hem keyfi uzantı hem normal görüntü kontrolleriyle sınar.

Düzeltme sonrasında aynı nesne ve aynı sürüm üzerinde karar verildiği gösterilir. Başka bir hata mesajı görmek veya uzantıyı değiştirmek tek başına yeterli değildir. Yerel ders/fixture sonuçları bu labın PHP, Apache, dosya sistemi veya ağ runtime'ını doğrulamaz.

## Alıştırmanın gerekçeli cevabı

Kontrol listesi: tam kapatma isteniyorsa aynı `Directory` bağlamında hem `AllowOverride None` hem `AllowOverrideList None`; çünkü iki ayarın izinleri birleşir. İstisna gerekiyorsa `AllowOverride` kategori izinleri ile `AllowOverrideList` directive izinlerinin birleşimi birlikte hesaplanmalı ve upload dizininde `AddType`/`AddHandler`/`SetHandler` açık kalmamalıdır. Buna handler/yürütme kapatma, kullanıcı adından bağımsız saklama adı, nokta ve yapılandırma dosyalarını reddetme, web root dışı depolama ve ayrı güvenli yayın katmanı eklenir. Her madde sürüm/modül bağlamında doğrulanır.

## Tamamlanma ve araç koşulu

Kamu labı, bir uzantı kara listesinin sunucunun dizin düzeyi yapılandırma dosyasını yüklemeye izin vermesi nedeniyle anlamsızlaşmasını gösterir. Tamamlanma koşulu, labın `/home/<LAB_IDENTIFIER>/secret` değerini elde edip banner'a teslim etmektir; bu not gerçek yapılandırma dosyası veya payload üretmez.

Kaynak Proxy, HTTP history ve Repeater kullanımını tarif eder; kurulu ürün sürümü ve edition bu görevde gözlenmedi.

İlgili dersler: [A08-02 - Dosya Adı Dönüşümleri ve Sunucu Yapılandırmasının Güven Sınırı](../academy/ps-a08-02.md) · [A08-01 - Dosya Yüklemede Kabul Saklama ve Çalıştırma Kararlarını Ayırmak](../academy/ps-a08-01.md)

## Araç ve okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Lab başlatma, giriş, dosya yükleme, payload üretme, dosya okuma, secret teslimi veya ağ otomasyonu yapılmadı. Kullanıcının öğrenmesi ve Academy hesabı bilinmiyor. Community solutions/Intigriti medyası izlenmedi; promosyon bağlantısı öğretim kanıtı sayılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-extension-blacklist-bypass)
