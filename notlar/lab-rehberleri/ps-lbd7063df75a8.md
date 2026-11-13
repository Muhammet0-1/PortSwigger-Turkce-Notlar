---
id: ps-lbd7063df75a8
title: Referer Yokluğunda Kontrolün Atlanmasını Ayırmak — Kademeli Rehber
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A16-01
- A16-05
- PF01
kaynaklar:
- https://portswigger.net/web-security/csrf/bypassing-referer-based-defenses/lab-referer-validation-depends-on-header-being-present
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A16-01](../academy/ps-a16-01.md), [A16-05](../academy/ps-a16-05.md), [PF01](../temeller/ps-pf01.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Referer Yokluğunda Kontrolün Atlanmasını Ayırmak — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** CSRF where Referer validation depends on header being present  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/csrf/bypassing-referer-based-defenses/lab-referer-validation-depends-on-header-being-present)

Yabancı Referer reddedilirken başlık yokluğunda LAB_VIEWER e-posta değişiminin kabulünü ve browser `no-referrer` davranışını birlikte göstermek.

Ön koşullar: [A16-01 - CSRF Mekanizması Tarayıcı Kimliği ve Kanıt Sınırı](../academy/ps-a16-01.md) · [A16-05 - Referer Denetiminde Eksik Başlık ve Yanlış URL Eşleşmesi](../academy/ps-a16-05.md) · [PF01 - HTTP Mesajını Bayt ve Anlam Katmanlarında Okumak](../temeller/ps-pf01.md)

## Önce kendi modelini kur

1. Doğru Referer, yabancı Referer ve hiç Referer olmaması nasıl ayrılıyor?
2. Proxyde elle silinen header browser PoC'sinde gerçekten yok mu?
3. Son e-posta değişimi mi, yalnız HTTP yanıtı mı gözlendi?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Normal e-posta isteğinde Referer ve token durumunu ayır.

> **Tip:** İpucu 2
> Yabancı origin Referer ile ret kontrolü kur.

> **Tip:** İpucu 3
> Başlığı tamamen kaldır; eksik durumun kabulünü son state ile ölç.

> **Tip:** İpucu 4
> Dış sayfanın meta `no-referrer` politikasını Network isteğinde doğrula.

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

Referer doğru/yabancı/yok için sunucu kararı ve browser karşılığını üç satırda yaz.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-sbd7063df75a8.md) oku. Çözüm notunun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution okundu. Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Referer headerı ve politika adının yazımı farklıdır; geçici lab hostu veya gerçek hesap kullanılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/csrf/bypassing-referer-based-defenses/lab-referer-validation-depends-on-header-being-present)
