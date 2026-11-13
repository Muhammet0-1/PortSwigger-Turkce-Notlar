---
id: ps-l76e884ff24ea
title: OAuth Dönüş Yolunda İkinci Sayfayı İncelemek
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A26-03
- PF10
kaynaklar:
- https://portswigger.net/web-security/oauth/lab-oauth-stealing-oauth-access-tokens-via-an-open-redirect
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A26-03](../academy/ps-a26-03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# OAuth Dönüş Yolunda İkinci Sayfayı İncelemek

## Lab kartı ve hedef

**Resmî başlık:** Stealing OAuth access tokens via an open redirect  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/oauth/lab-oauth-stealing-oauth-access-tokens-via-an-open-redirect)

Resmî hedef yönetici access tokenıyla API anahtarına erişip lab teslim alanında doğrulamaktır. Kaynak Note, client UI hesabına girişin anahtarı göstermediğini açıklar; gerçek anahtar saklanmaz.

Ön koşullar: [A26-03 - OAuth Callback Hedefi ve Code Token Sızıntı Zincirleri](../academy/ps-a26-03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Callback kabulü origin ile mi tam URI ile mi tanımlanıyor?
2. Browser URL’si ile sunucunun aldığı request-target aynı veriyi mi içerir?
3. Client ekranı ile kaynak API aynı yetkiyi mi gösterir?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Dönüş yolundaki her hopu ayrı çiz.

> **Tip:** İpucu 2
> Hassas artefaktın hangi URL parçasında olduğunu kaydet.

> **Tip:** İpucu 3
> Kaynak Note içindeki UI ve API ayrımını tamamlanma ölçütüne ekle.

İpuçları açıklama içinde katlanır; önce soruları yanıtla. Exact kamu payloadı, credential, geçici lab hostu, gerçek kullanıcı değeri ve token kasaya alınmadı.

## Kanıt defteri

| Alan | Kaynaktan bilinen | Kullanıcının yetkili çalışmasında doldurulacak |
|---|---|---|
| Kapsam | Kamu lab URL'si ve zorluk | Başlatılan kesin lab örneği ve zaman |
| Baseline | Labın normal davranış sınıfı | Başlangıç isteği/yanıtı ve aktör |
| Mekanizma | Kamu açıklamasındaki sınır | Kontrollü değişken, tarayıcı bağlamı, negatif kontrol |
| Etki | Resmî tamamlanma koşulu | Etkiyi ve son durumu gösteren kanıt |
| İlerleme | Bu görevde canlı lab yok | Kullanıcının beyanı veya doğrulanmış kayıt |

## Alıştırma

Her hopta origin, path, query ve fragment sütunlarını ayrı gösteren bir tablo tasarla.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s76e884ff24ea.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Kaynak sayfa browser ve HTTP akışı incelemesi gerektirir; bu not araç kurulumu veya canlı çalışma sonucu değildir. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/oauth/lab-oauth-stealing-oauth-access-tokens-via-an-open-redirect)
