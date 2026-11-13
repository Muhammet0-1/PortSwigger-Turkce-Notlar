---
id: ps-l7894f7af9ec1
title: Yansımayı ve Yanıt Güvenlik Başlığını Birlikte Okumak
tur: lab rehberi
seviye: expert
on_kosullar:
- A15-02
- A15-09
- PF02
- PF05
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-csp-bypass
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A15-02](../academy/ps-a15-02.md), [A15-09](../academy/ps-a15-09.md), [PF02](../temeller/ps-pf02.md), [PF05](../temeller/ps-pf05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Yansımayı ve Yanıt Güvenlik Başlığını Birlikte Okumak

## Lab kartı ve hedef

**Resmî başlık:** Reflected XSS protected by CSP, with CSP bypass  
**Zorluk:** EXPERT  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-csp-bypass)

Aynı requestin HTML yansımasını ve CSP headerını etkileyerek Chrome'da inline script izninin nasıl değişebildiğini anlamak.

Ön koşullar: [A15-02 - Reflected XSS İstek Yanıt ve Bağlam Kontrolü](../academy/ps-a15-02.md) · [A15-09 - CSP Kaynak Politikası XSS Azaltımı ve Tarayıcı Koşulları](../academy/ps-a15-09.md) · [PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md) · [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. İlk HTML yansıması neden uyarı üretmiyor?
2. `report-uri` içindeki token query değeri CSP headerına nasıl taşınıyor?
3. Enjekte edilen `script-src-elem` kuralı ile mevcut `script-src` ilişkisi hangi browserda test edilmiş?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Önce basit HTML yansımasını ve CSP violation sonucunu ayır.

> **Tip:** İpucu 2
> Response headerdaki report-uri tokenını request query ile eşle.

> **Tip:** İpucu 3
> HTML injection ve policy injection iki ayrı kontrol yüzeyidir.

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

LAB_SEARCH ve LAB_POLICY_TOKEN için request → response body/header → Chrome policy parse → script sonucu grafiği çiz.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s7894f7af9ec1.md) oku. Çözüm notunun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution okundu. Bağlı community medya başlıkları yalnız görüldü (2); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Response headerı veya Chrome policy gerçek labda değiştirilmedi; arama isteği gönderilmedi. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-csp-bypass)
