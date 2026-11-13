---
id: ps-ld6a546cc6d49
title: Yüklemede Doğrulama Öncesi Yayın Yarışı
tur: lab rehberi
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
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A08-04](../academy/ps-a08-04.md), [A09-01](../academy/ps-a09-01.md), [A09-03](../academy/ps-a09-03.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab yok  

# Yüklemede Doğrulama Öncesi Yayın Yarışı

## Lab kartı ve hedef

**Resmî başlık:** Web shell upload via race condition  
**Seviye:** EXPERT  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-race-condition)

Kamu labı, güçlü içerik kontrolünün dosya önce herkese açık dizine taşındığı için yarış penceresini kapatamadığı bir işleme sırası gösterir. Tamamlanma koşulu `/home/<LAB_IDENTIFIER>/secret` değerini lab içinde elde edip banner'a teslim etmektir. Bu çalışmada eşzamanlı istek, Turbo Intruder veya canlı lab kullanılmaz.

Ön koşullar: [A08-04 - Yüklemede Karantina Yayınlama ve Yarış Sınırı](../academy/ps-a08-04.md) · [A09-01 - Yarış Durumunda Ortak Durum ve Atomik Karar](../academy/ps-a09-01.md) · [A09-03 - Uç Nokta Sayısı Session Kilidi ve Ara Nesne Durumunu Ayırmak](../academy/ps-a09-03.md)

## Önce kendi modelini kur

1. Dosyanın durumları `received`, `quarantined`, `validated`, `published`, `rejected` olarak açık mı?
2. Hangi anda GET rotası nesneyi bulabilir ve bu an doğrulama kararından önce mi?
3. Tarayıcı kontrolü ile silme arasında dışarıdan gözlenebilir bir sürüm var mı?
4. POST ve GET gözlemlerinin aynı nesne/sürüm için olduğu nasıl bağlanır?

İstek alanını, kabul kararını, kalıcı nesneyi ve yayınlanan temsili ayrı satırlarda tut. Bir yükleme yanıtının başarılı olması dosyanın güvenli olduğunu; bir ret yanıtı da dosyanın hiçbir yerde kalmadığını tek başına kanıtlamaz. Her gözlem için nesne kimliği, sürüm ve hangi tüketicinin hangi baytları okuduğu yazılmalıdır.

## Artan ipuçları

> **Tip:** İpucu 1
> Kaynak hint kodunda `move_uploaded_file`, kontroller ve `unlink` sırasını bir durum diyagramına dönüştür.

> **Tip:** İpucu 2
> Sonunda silinen dosyanın kısa süreli yayınlanması, güvenli atomik yayın invariantını yine ihlal eder.

> **Tip:** İpucu 3
> Kaynak geniş pencere için iki Repeater isteğinin mümkün olduğunu, daha dar pencereler için Turbo Intruder yaklaşımını anlatır; burada ikisi de çalıştırılmaz.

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

Karantina tabanlı atomik yayın tasarla. Aynı anahtarın eski ve yeni sürümü varken GET'in hangi sürümü görebileceğini ve ret durumunda hangi nesnenin silineceğini belirt.

Önce kendi gerekçeni yaz, sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-sd6a546cc6d49.md) geç. Çözüm notunun varlığı labın çalıştırıldığı veya çözüldüğü anlamına gelmez.

## Araç ve okuma sınırı

Kamu sayfasının lab açıklaması, varsa Hint/Note ve Solution gövdesi okundu. Sayfadaki Community solutions başlığı görüldü; bağlı video/medya izlenmedi. Kaynak Proxy, HTTP history ve Repeater akışını adlandırır, fakat bu görevde Burp ile canlı istek gönderilmedi. Kurulu Burp sürümü ve edition bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-race-condition)
