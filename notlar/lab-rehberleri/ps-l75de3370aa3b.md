---
id: ps-l75de3370aa3b
title: Multipart Content Type Beyanıyla Dosya Türü Kontrolünü Ayırmak
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A08-01
- PF01A
kaynaklar:
- https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-content-type-restriction-bypass
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A08-01](../academy/ps-a08-01.md), [PF01A](../temeller/ps-pf01a.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab yok  

# Multipart Content Type Beyanıyla Dosya Türü Kontrolünü Ayırmak

## Lab kartı ve hedef

**Resmî başlık:** Web shell upload via Content-Type restriction bypass  
**Seviye:** APPRENTICE  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-content-type-restriction-bypass)

Kamu labı, multipart dosya parçasındaki kullanıcı denetimli `Content-Type` alanını gerçek içerik doğrulaması gibi kullanan bir kabul kararını gösterir. Tamamlanma koşulu, `/home/<LAB_IDENTIFIER>/secret` değerini yalnız lab içinde elde edip banner'a teslim etmektir; credential ve secret bu notta saklanmaz.

Ön koşullar: [A08-01 - Dosya Yüklemede Kabul Saklama ve Çalıştırma Kararlarını Ayırmak](../academy/ps-a08-01.md) · [PF01A - Form JSON XML ve Multipart Gövdelerini Karşılaştırmak](../temeller/ps-pf01a.md)

## Önce kendi modelini kur

1. HTTP isteğinin genel Content-Type başlığı ile multipart parçanın Content-Type başlığı birbirinden ayrılıyor mu?
2. Sunucu kararını istemcinin beyanına mı, magic byte/decoder sonucuna mı bağlıyor?
3. Kabul edilen dosya hangi adla ve hangi yürütme politikasında yayımlanıyor?
4. Bir ret mesajının ardından baytların gerçekten saklanmadığı nasıl doğrulanır?

İstek alanını, kabul kararını, kalıcı nesneyi ve yayınlanan temsili ayrı satırlarda tut. Bir yükleme yanıtının başarılı olması dosyanın güvenli olduğunu; bir ret yanıtı da dosyanın hiçbir yerde kalmadığını tek başına kanıtlamaz. Her gözlem için nesne kimliği, sürüm ve hangi tüketicinin hangi baytları okuduğu yazılmalıdır.

## Artan ipuçları

> **Tip:** İpucu 1
> Normal görüntünün POST gövdesinde dosya parçasına ait başlıkları ayrı bir tabloya çıkar.

> **Tip:** İpucu 2
> Dosya adı, parça Content-Type değeri ve baytları üç bağımsız değişken olarak düşün.

> **Tip:** İpucu 3
> Kaynak çözüm yalnız bir beyanı değiştirir; bu, gerçek görüntü doğrulaması yapılmadığını düşündüren kaynaksal kanıttır.

Bu ipuçları kamu açıklaması ve varsa `Hint` bölümünün mekanizmasını öğretmek içindir. Payload, gerçek secret, lab credential'ı veya çalışan istek dizisi içermez.

## Kanıt defteri

| Alan | Kaynaktan bilinen | Kullanıcının çalışmasında doldurulacak |
|---|---|---|
| Kapsam | Kamu lab URL'si ve zorluk etiketi | Başlatılan kesin lab örneği ve zaman |
| Baseline | Normal avatar akışının kaynakta var olduğu | Gerçek istek/yanıt ve nesne sürümü |
| Aday mekanizma | Kabul-saklama-yayınlama zincirindeki kaynak kusuru | Pozitif ve ret kontrolleriyle gözlem |
| Tamamlanma | Lab secret değerinin banner'a teslimi | Gerçek değer saklanmadan başarı kaydı |
| İlerleme | Bu görevde canlı lab yok | Kullanıcının kendi beyanı veya kanıtı |

Kaynakta örnek hesap bilgisi görünse bile kasaya kopyalanmadı. Kullanıcının Academy hesabı ve öğrenme durumu bilinmiyor.

## Alıştırma

Bir API `image/jpeg` beyanı gördüğünde dosyayı kabul ediyor. En az dört karşı örnek sınıfı ve güvenli karar için gereken sunucu tarafı kanıtları yaz.

Önce kendi gerekçeni yaz, sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-s75de3370aa3b.md) geç. Çözüm notunun varlığı labın çalıştırıldığı veya çözüldüğü anlamına gelmez.

## Araç ve okuma sınırı

Kamu sayfasının lab açıklaması, varsa Hint/Note ve Solution gövdesi okundu. Sayfadaki Community solutions başlığı görüldü; bağlı video/medya izlenmedi. Kaynak Proxy, HTTP history ve Repeater akışını adlandırır, fakat bu görevde Burp ile canlı istek gönderilmedi. Kurulu Burp sürümü ve edition bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-content-type-restriction-bypass)
