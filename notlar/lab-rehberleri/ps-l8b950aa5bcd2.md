---
id: ps-l8b950aa5bcd2
title: Üçüncü Taraf İstemci Kodunda Kaynak ve Aktör İzlemek
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A28-02
- PF10
kaynaklar:
- https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-client-side-prototype-pollution-in-third-party-libraries
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A28-02](../academy/ps-a28-02.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Üçüncü Taraf İstemci Kodunda Kaynak ve Aktör İzlemek

## Lab kartı ve hedef

**Resmî başlık:** Client-side prototype pollution in third-party libraries  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-client-side-prototype-pollution-in-third-party-libraries)

Kart DOM Invader ile source ve DOM XSS gadgetı bulunmasını, sağlanan exploit server üzerinden kurban tarayıcısında document.cookie içeriğini alert ile göstermeyi ister. Gerçek cookie alınmadı, teslim veya lab işlemi yapılmadı.

Ön koşullar: [A28-02 - İstemci Prototype Pollution Kaynaklarını ve Gadgetlarını Ayırmak](../academy/ps-a28-02.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Kart neden kendi tarayıcındaki sonuçtan ayrı bir kurban koşulu tanımlıyor?
2. Minified dış kütüphane incelemesinde araç çıktısı hangi kanıtı sağlar?
3. İstenen belge bilgisiyle basit alert sonucu neden aynı değildir?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Aktörleri öğrenen ve lab kurbanı olarak ayrı kaydet.

> **Tip:** İpucu 2
> Kartın önerdiği aracı keşif desteği olarak konumlandır.

> **Tip:** İpucu 3
> Son kabul ölçütünde hem tarayıcı bağlamını hem istenen davranışı belirt.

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

Kendi bağlamı ve kurban bağlamı için ayrı başarı koşulları yaz; hiçbir gerçek cookie değeri ekleme.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s8b950aa5bcd2.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (2); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Kamu lab kartı ve notları okundu. Tarayıcı, canlı lab, exploit server, extension veya ağ deneyi yürütülmedi. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-client-side-prototype-pollution-in-third-party-libraries)
