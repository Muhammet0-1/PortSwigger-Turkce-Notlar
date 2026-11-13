---
id: ps-ld51cab07e9a4
title: Verilmiş Yönetim Yetkisinde Sunucu İşlem Sınırını İncelemek
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A28-05
- PF10
kaynaklar:
- https://portswigger.net/web-security/prototype-pollution/server-side/lab-remote-code-execution-via-server-side-prototype-pollution
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A28-05](../academy/ps-a28-05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Verilmiş Yönetim Yetkisinde Sunucu İşlem Sınırını İncelemek

## Lab kartı ve hedef

**Resmî başlık:** Remote code execution via server-side prototype pollution  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/prototype-pollution/server-side/lab-remote-code-execution-via-server-side-prototype-pollution)

Kart başlangıçta yönetim yetkisi verilen hesapla source ve komut gadgetını bulmayı, belirtilen eğitim dosyasının silinmesini ister. Açık Hint sinkin yönetici işlevi tetiklenince çağrıldığını söyler. Dosya işlemi veya komut yürütülmedi.

Ön koşullar: [A28-05 - Sunucu Prototype Pollution ile Child Process Sınırını Açıklamak](../academy/ps-a28-05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Kartta yönetim yetkisinin başlangıçta verilmesi etki raporunu nasıl değiştirir?
2. Açık Hint source ile sink arasında hangi zaman ayrımını kuruyor?
3. Görev hatası ile istenen son dosya etkisi neden ayrı kanıtlardır?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Verilen yetkiyi kazanılmış sonuç olarak yazma.

> **Tip:** İpucu 2
> Girdi isteği ve yönetici işlevini ayrı olaylar olarak modelle.

> **Tip:** İpucu 3
> Yıkıcı son koşulu kaynak açıklaması olarak tut, gözlenmiş sonuç diye sunma.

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

Source isteği, yönetim tetikleyicisi ve son etki için üç olaylı zaman çizelgesi tasarla.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-sd51cab07e9a4.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (4); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Kamu lab kartı ve notları okundu. Tarayıcı, canlı lab, exploit server, extension veya ağ deneyi yürütülmedi. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/prototype-pollution/server-side/lab-remote-code-execution-via-server-side-prototype-pollution)
