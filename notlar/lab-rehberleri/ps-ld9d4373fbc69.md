---
id: ps-ld9d4373fbc69
title: Tırnaklı Nitelikte Yansıma ve Etkileşimi İzlemek
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A15-05
- PF02
- PF05
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A15-05](../academy/ps-a15-05.md), [PF02](../temeller/ps-pf02.md), [PF05](../temeller/ps-pf05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Tırnaklı Nitelikte Yansıma ve Etkileşimi İzlemek

## Lab kartı ve hedef

**Resmî başlık:** Reflected XSS into attribute with angle brackets HTML-encoded  
**Zorluk:** APPRENTICE  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded)

Açılı ayraçlar kodlandığında da tırnaklı nitelik sınırının ayrı bir güvenlik sınırı olduğunu görmek.

Ön koşullar: [A15-05 - XSS HTML Öznitelik JavaScript ve Şablon Bağlamları](../academy/ps-a15-05.md) · [PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md) · [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Marker hangi tagın hangi tırnaklı niteliğine giriyor?
2. Açılı ayraç encode edilirken tırnak nasıl işleniyor?
3. PoC hangi kullanıcı olayına bağlı?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Zararsız markerla response içindeki tam nitelik sınırını bul.

> **Tip:** İpucu 2
> Yeni tag gerekmeyen bir attribute ekleme olasılığını düşün.

> **Tip:** İpucu 3
> Kendi tıklama/hover gözlemini simüle kurbanla aynı sayma; resmî Hint bu farkı vurgular.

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

HTML text encoding ve quoted attribute encoding için gereken karakterleri karşılaştır; hover olmayan tarayıcıda sonucu tahmin et.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-sd9d4373fbc69.md) oku. Çözüm notunun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution okundu. Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Bu taslak arama isteği veya kurban hover olayı üretmedi. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded)
