---
id: ps-l846c1ddd4b04
title: Yerel Sunucu Güvenini İkinci İstek Yetkisinden Ayırmak
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A10-01
- A10-02
kaynaklar:
- https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/ağ isteği yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A10-01](../academy/ps-a10-01.md), [A10-02](../academy/ps-a10-02.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/ağ isteği yok  

# Yerel Sunucu Güvenini İkinci İstek Yetkisinden Ayırmak

## Lab kartı ve hedef

**Resmî başlık:** Basic SSRF against the local server  
**Seviye:** APPRENTICE  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost)

Kamu labı, stok kontrolü yapan sunucu bileşeninin kendi yerel yönetim arayüzüne kullanıcı adına istek gönderebilmesini öğretir. Kaynak tamamlanma koşulu, labın belirlediği yönetim işlemiyle atanmış test kullanıcısını silmektir; gerçek kullanıcı adı, adres veya işlem bu kasada saklanmaz ve canlı eylem yapılmaz.

Ön koşullar: [A10-01 - Sunucu İsteğinde Aktör Hedef ve Yetki Sınırlarını Ayırmak](../academy/ps-a10-01.md) · [A10-02 - URL Kararını Parser Redirect ve DNS Adımlarına Bağlamak](../academy/ps-a10-02.md)

## Önce kendi modelini kur

1. Tarayıcının doğrudan erişimi ile sunucu fetcher'ının erişimi hangi kimlik ve ağ yolunu kullanıyor?
2. Yerel bağlantıya güvenen yönetim arayüzü hangi authentication/authorization kapısını atlıyor?
3. Stok işlevinin izinli hedefi ve yöntemi açık bir sunucu kaydından mı, serbest URL'den mi geliyor?
4. Yönetim sayfasını okumak ile durum değiştiren işlemi tamamlamak hangi ayrı kanıtları gerektiriyor?

İlk kullanıcı isteği ile sunucunun ikinci isteğini ayrı mesajlar olarak çiz. Her biri için aktör, hedef, servis kimliği, yöntem, bağlantı adresi ve son iş etkisini yaz. Status, hata mesajı, OAST olayı veya farklı uzunluk tek başına bütün zinciri kanıtlamaz.

## Kaynak Note ve artan ipuçları

> **Tip:** İpucu 1
> Önce yönetim arayüzüne doğrudan erişimin reddedildiği baseline ile sunucu üzerinden alınan cevabı ayır.

> **Tip:** İpucu 2
> `Yerel` veya `aynı makine` özelliğini güvenilir aktör kimliği olarak kabul etme.

> **Tip:** İpucu 3
> Kaynak çözüm stok URL alanını labın yerel yönetim hedefiyle değiştirir; kasada kesin adres ve kullanıcı tutulmaz.

İpuçları yalnız kamu labının mekanizmasını ve varsa `Note` sınırını öğretir. Kaynaktaki kesin iç adres, atanmış kullanıcı, payload, Collaborator alanı veya tarama dizisi kasaya kopyalanmadı.

## Kanıt defteri

| Alan | Kaynaktan bilinen | Kullanıcının çalışmasında doldurulacak |
|---|---|---|
| Kapsam | Kamu lab URL'si ve zorluk | Başlatılan kesin lab örneği/zaman |
| Baseline | Normal stok/ürün akışı | Gerçek istek ve normal sonuç |
| Aday | Kaynağın anlattığı SSRF/yorumlama zinciri | Dar sinyal ve alternatif açıklamalar |
| Son etki | Resmî tamamlanma koşulu | Gerçek kalıcı lab sonucu |
| İlerleme | Bu görevde canlı lab yok | Kullanıcının beyanı/kanıtı |

Gerçek target, iç ağ, kullanıcı veya OAST değeri saklanmaz. Kullanıcının Academy hesabı ve öğrenme durumu bilinmiyor.

## Alıştırma

Yerel yönetim arayüzü için ağ kaynağı, servis kimliği, kullanıcı işlemi ve nesne yetkisini ayrı sütunlarla bir karar tablosuna dönüştür.

Önce kendi gerekçeni yaz; sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-s846c1ddd4b04.md) geç. Çözüm notunun varlığı labı çalıştırılmış veya çözülmüş yapmaz.

## Araç medya ve okuma sınırı

Kaynak Repeater kullanır; sayfa belirli edition veya minimum sürüm söylemez. Kurulu sürüm/edition bilinmiyor. Kamu HTML açıklaması, varsa Note ve Solution okundu. Sayfada 3 community video iframe'i keşfedildi; hiçbiri izlenmedi. Proxy/Repeater/Intruder/Collaborator adları kaynak akışını açıklar, fakat bu görevde istek veya araç çalıştırılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost)
