---
id: ps-lb481d2c1c29e
title: Stok Seçicisinin Ürettiği HTML Ağacını İzlemek
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A15-04
- A15-05
- PF02
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink-inside-select-element
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A15-04](../academy/ps-a15-04.md), [A15-05](../academy/ps-a15-05.md), [PF02](../temeller/ps-pf02.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Stok Seçicisinin Ürettiği HTML Ağacını İzlemek

## Lab kartı ve hedef

**Resmî başlık:** DOM XSS in document.write sink using source location.search inside a select element  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink-inside-select-element)

`storeId` query değerinin `select` içindeki yeni `option`a taşınmasını ve kapanış etiketinin parser konumunu nasıl değiştirdiğini anlamak.

Ön koşullar: [A15-04 - DOM XSS Source Sink Dönüşüm ve Canlı Tarayıcı Kanıtı](../academy/ps-a15-04.md) · [A15-05 - XSS HTML Öznitelik JavaScript ve Şablon Bağlamları](../academy/ps-a15-05.md) · [PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Query parametresi hangi JS değişkeninden okunuyor?
2. `document.write` çağrısı `select` içinde hangi öğeyi üretir?
3. Yeni öğenin oluşması için hangi açık yapı sınırları kapanmalı?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Normal stok seçicisinin HTML iskeletini incele.

> **Tip:** İpucu 2
> Benzersiz markerın açılır listedeki metin ve kaynak DOM konumunu bul.

> **Tip:** İpucu 3
> Önce option, sonra select kapanışını düşün; veri henüz yürütülmüş sayılmaz.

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

`select > option` altında kalan metinle select dışına eklenen öğenin DOM ağaç farkını çiz.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-sb481d2c1c29e.md) oku. Çözüm notunun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution okundu. Bağlı community medya başlıkları yalnız görüldü (4); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Ürün sayfası/lab açılmadı, query gönderilmedi. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink-inside-select-element)
