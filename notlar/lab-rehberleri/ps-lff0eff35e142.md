---
id: ps-lff0eff35e142
title: Uzantı Kara Listesi ve Apache Yapılandırma Dosyası Sınırı
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A08-02
- A08-01
kaynaklar:
- https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-extension-blacklist-bypass
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A08-02](../academy/ps-a08-02.md), [A08-01](../academy/ps-a08-01.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab yok  

# Uzantı Kara Listesi ve Apache Yapılandırma Dosyası Sınırı

## Lab kartı ve hedef

**Resmî başlık:** Web shell upload via extension blacklist bypass  
**Seviye:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-extension-blacklist-bypass)

Kamu labı, bir uzantı kara listesinin sunucunun dizin düzeyi yapılandırma dosyasını yüklemeye izin vermesi nedeniyle anlamsızlaşmasını gösterir. Tamamlanma koşulu, labın `/home/<LAB_IDENTIFIER>/secret` değerini elde edip banner'a teslim etmektir; bu not gerçek yapılandırma dosyası veya payload üretmez.

Ön koşullar: [A08-02 - Dosya Adı Dönüşümleri ve Sunucu Yapılandırmasının Güven Sınırı](../academy/ps-a08-02.md) · [A08-01 - Dosya Yüklemede Kabul Saklama ve Çalıştırma Kararlarını Ayırmak](../academy/ps-a08-01.md)

## Önce kendi modelini kur

1. Filtre yalnız yürütülebilir uzantıları mı, sunucu davranışını değiştiren yapılandırma adlarını da mı düşünür?
2. Apache sürümü, mod_php kullanımı ve `AllowOverride`/`AllowOverrideList` politikası gerçekten biliniyor mu?
3. `AddType`, `AddHandler` ve `SetHandler` aynı semantikmiş gibi mi ele alınıyor?
4. Yapılandırma yüklemesi sonraki dosyaların yorumlanmasını hangi dizin kapsamıyla etkiliyor?

İstek alanını, kabul kararını, kalıcı nesneyi ve yayınlanan temsili ayrı satırlarda tut. Bir yükleme yanıtının başarılı olması dosyanın güvenli olduğunu; bir ret yanıtı da dosyanın hiçbir yerde kalmadığını tek başına kanıtlamaz. Her gözlem için nesne kimliği, sürüm ve hangi tüketicinin hangi baytları okuduğu yazılmalıdır.

## Artan ipuçları

> **Tip:** İpucu 1
> Kaynak iki ayrı yükleme gerektiğini söyler; önce davranış politikasını, sonra bu politikadan yararlanan içeriği düşün.

> **Tip:** İpucu 2
> Yanıt başlıklarındaki sunucu ailesi, etkin modül ve override yetkisini tek başına kanıtlamaz.

> **Tip:** İpucu 3
> Lab özelinde `.htaccess` ve mod_php ilişkisi vardır; bunu tüm Apache kurulumlarına genelleme.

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

Bir upload dizini için Apache savunma kontrol listesi yaz: override yetkisi, handler, yürütme, dosya adı ve ayrı origin/yayın katmanı başlıklarını ayır.

Önce kendi gerekçeni yaz, sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-sff0eff35e142.md) geç. Çözüm notunun varlığı labın çalıştırıldığı veya çözüldüğü anlamına gelmez.

## Araç ve okuma sınırı

Kamu sayfasının lab açıklaması, varsa Hint/Note ve Solution gövdesi okundu. Sayfadaki Community solutions başlığı görüldü; bağlı video/medya izlenmedi. Kaynak Proxy, HTTP history ve Repeater akışını adlandırır, fakat bu görevde Burp ile canlı istek gönderilmedi. Kurulu Burp sürümü ve edition bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-extension-blacklist-bypass)
