---
id: ps-s75de3370aa3b
title: Multipart Content Type Beyanıyla Dosya Türü Kontrolünü Ayırmak Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A08-01
- PF01A
kaynaklar:
- https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-content-type-restriction-bypass
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A08-01](../academy/ps-a08-01.md), [PF01A](../temeller/ps-pf01a.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab yok  

# Multipart Content Type Beyanıyla Dosya Türü Kontrolünü Ayırmak Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-content-type-restriction-bypass) bu anlatımın kaynağıdır. **APPRENTICE** seviyesindeki labın HTML açıklaması ve Solution bölümü okundu; canlı lab başlatılmadı. İngilizce başlık alias olarak korundu. Kaynaktaki credential ve secret değerleri kasaya alınmadı.

## Mekanizma ve korunacak ilişki

Multipart parça başlıkları istemci tarafından üretilir ve güven sınırının dışındadır. Kaynak senaryosunda sunucu, parça `Content-Type` değerini görüntü türüne çevirince yürütülebilir içeriği kabul eder; dosya adı ve yayın konumu da yürütmeye izin verdiği için kabul hatası RCE zincirine dönüşür. MIME beyanının değişmesi baytları değiştirmez.

## Kamu çözümünün açıklamalı akışı

1. Kamu çözümü normal avatar yüklemesiyle GET yayın yolunu ve yükleme POST'unu Proxy HTTP history içinde bulur.

2. İlk sunucu tarafı kod yükleme denemesi, yalnız görüntü MIME türlerine izin verildiğini söyleyen bir ret yanıtı üretir.

3. Kaynak, aynı multipart parçanın kullanıcı denetimli `Content-Type` değerini görüntü türüne çevirip isteği Repeater'da yeniden göndermeyi anlatır; dosya baytları bu adımda görüntüye dönüşmez.

4. Kabul edilen sunucu tarafı dosya kendi yayın URL'sinden çağrıldığında kaynak, lab secret çıktısını bekler ve banner teslimini tamamlanma koşulu sayar.

Akış, kamu kaynağındaki mekanizmanın açıklamasıdır; çalıştırılmış bir exploit, HTTP kaydı veya başarı beyanı değildir. Tam payload ve otomasyon kodları kasaya kopyalanmaz.

## Pozitif kontrol ret kontrolü ve alternatifler

Normal JPEG/PNG decode edilip yeniden kodlanabiliyorsa pozitif kontrol bunu kanıtlamalıdır. Ret kontrolleri; doğru MIME/yanlış bayt, yanlış MIME/doğru bayt, bozuk görüntü, polyglot ve büyük/sıkıştırılmış içerik sınıflarını ayırır. Yalnız hata mesajına değil saklama, yayın ve yürütme sonuçlarına bakılır. Decoder hatasının güvenli kapalı davranışa dönüştüğü ayrıca kaydedilir.

Yalnız başarılı yanıtı seçmek veya başarısız denemeleri silmek kanıtı bozar. Normal kullanımın çalışması, yasak girdinin reddedilmesi ve ret sonrasında erişilebilir kalıcı nesne bulunmaması birlikte değerlendirilir. Yanıt kodu, mesaj, saklama sonucu, yayın davranışı ve yorumlayıcı davranışı ayrı alanlardır.

## Düzeltme ve tekrar sınama

İstemci MIME beyanını yalnız ipucu kabul et. Sunucuda boyut sınırı, dosya imzası, tam decoder yüklemesi ve gerekiyorsa yeniden kodlama uygula; kabul edilen nesneyi yürütülemez karantinada tutup atomik biçimde yayımla. Uygulama kökü dışındaki depodan sabit güvenli response başlıklarıyla servis et. Retten sonra geçici ve kalıcı kopya kalmadığını denetle.

Düzeltme sonrasında aynı nesne ve aynı sürüm üzerinde karar verildiği gösterilir. Başka bir hata mesajı görmek veya uzantıyı değiştirmek tek başına yeterli değildir. Yerel ders/fixture sonuçları bu labın PHP, Apache, dosya sistemi veya ağ runtime'ını doğrulamaz.

## Alıştırmanın gerekçeli cevabı

Karşı örnekler: `image/jpeg` beyanlı yürütülebilir metin, doğru JPEG imzası taşıyan ama decoder'ın reddettiği bozuk veri, geçerli görüntü içine eklenmiş ikinci dil/polyglot ve kaynak tüketimini aşan görüntü bombasıdır. Güvenli karar; boyut, güvenilir decoder, yeniden kodlama, yürütülemez saklama ve güvenli yayın politikalarının birlikte kanıtlanmasını gerektirir.

## Tamamlanma ve araç koşulu

Kamu labı, multipart dosya parçasındaki kullanıcı denetimli `Content-Type` alanını gerçek içerik doğrulaması gibi kullanan bir kabul kararını gösterir. Tamamlanma koşulu, `/home/<LAB_IDENTIFIER>/secret` değerini yalnız lab içinde elde edip banner'a teslim etmektir; credential ve secret bu notta saklanmaz.

Kaynak Proxy, HTTP history ve Repeater kullanımını tarif eder; kurulu ürün sürümü ve edition bu görevde gözlenmedi.

İlgili dersler: [A08-01 - Dosya Yüklemede Kabul Saklama ve Çalıştırma Kararlarını Ayırmak](../academy/ps-a08-01.md) · [PF01A - Form JSON XML ve Multipart Gövdelerini Karşılaştırmak](../temeller/ps-pf01a.md)

## Araç ve okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Lab başlatma, giriş, dosya yükleme, payload üretme, dosya okuma, secret teslimi veya ağ otomasyonu yapılmadı. Kullanıcının öğrenmesi ve Academy hesabı bilinmiyor. Community solutions/Intigriti medyası izlenmedi; promosyon bağlantısı öğretim kanıtı sayılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-content-type-restriction-bypass)
