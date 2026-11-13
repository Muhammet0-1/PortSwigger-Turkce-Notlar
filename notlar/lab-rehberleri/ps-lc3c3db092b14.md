---
id: ps-lc3c3db092b14
title: Çalışmayan Script ile Çalışan Form Akışını Ayırmak
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A15-08
- A15-09
- A15-07
- PF05
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-very-strict-csp-with-dangling-markup-attack
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A15-08](../academy/ps-a15-08.md), [A15-09](../academy/ps-a15-09.md), [A15-07](../academy/ps-a15-07.md), [PF05](../temeller/ps-pf05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Çalışmayan Script ile Çalışan Form Akışını Ayırmak

## Lab kartı ve hedef

**Resmî başlık:** Reflected XSS protected by very strict CSP, with dangling markup attack  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-very-strict-csp-with-dangling-markup-attack)

CSP scripti engellese de eksik `form-action` kuralı yüzünden formun dış hedefe gönderilebilmesi ve CSRF tokenı etki zincirini anlamak.

Ön koşullar: [A15-08 - Dangling Markup Script Olmadan Veri Yakalama Sınırı](../academy/ps-a15-08.md) · [A15-09 - CSP Kaynak Politikası XSS Azaltımı ve Tarayıcı Koşulları](../academy/ps-a15-09.md) · [A15-07 - XSS Etkisi Oturum Verisi ve CSRF Koruması İlişkisi](../academy/ps-a15-07.md) · [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Inline script CSP tarafından engellenirken form gönderimi hangi directive'e bağlı?
2. Butonun `formaction` ve `formmethod=get` nitelikleri varsayılan form davranışını nasıl değiştirir?
3. Tokenın dış istekte bulunmasıyla hesap e-postasının değişmesi hangi ayrı aşamalardır?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Önce email alanının istemci validasyonunu, sonra query yansımasını, sonra CSP konsolunu ayır.

> **Tip:** İpucu 2
> Gizli `csrf` inputunun formda kalıp kalmadığını DOM'da düşün.

> **Tip:** İpucu 3
> POST body yerine GET query seçimi alıcı logunda hangi veriyi görünür yapar?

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

LAB_EMAIL → kırılan attribute sınırı → Click butonu → dış GET → LAB_CSRF_TOKEN → hesap POST zincirini çiz; gerçek adres/token koyma.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-sc3c3db092b14.md) oku. Çözüm notunun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution okundu. Bağlı community medya başlıkları yalnız görüldü (2); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Hesaba giriş, gerçek e-posta, token, exploit server veya kurbana teslim yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-very-strict-csp-with-dangling-markup-attack)
