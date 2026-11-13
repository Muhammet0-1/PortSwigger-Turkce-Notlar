---
id: ps-l5e150f0e6b6f
title: HTML WAF İçinde SVG Namespace Davranışını Ayırmak
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A15-02
- A15-05
- PF05
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/contexts/lab-some-svg-markup-allowed
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A15-02](../academy/ps-a15-02.md), [A15-05](../academy/ps-a15-05.md), [PF05](../temeller/ps-pf05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# HTML WAF İçinde SVG Namespace Davranışını Ayırmak

## Lab kartı ve hedef

**Resmî başlık:** Reflected XSS with some SVG markup allowed  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-some-svg-markup-allowed)

Engelli HTML taglarının yanında izinli SVG alt öğe ve olayın browserda yürütmeye ulaşıp ulaşmadığını ayrıştırmak.

Ön koşullar: [A15-02 - Reflected XSS İstek Yanıt ve Bağlam Kontrolü](../academy/ps-a15-02.md) · [A15-05 - XSS HTML Öznitelik JavaScript ve Şablon Bağlamları](../academy/ps-a15-05.md) · [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. WAF SVG kökünü ve hangi alt öğeyi ayrı ayrı kabul ediyor?
2. İzinli event animasyon başlangıcında mı, kullanıcı eyleminde mi doğuyor?
3. SVG namespace içindeki olay desteği browsera nasıl bağlı?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Tag ailesini SVG kök/alt öğe olarak incele.

> **Tip:** İpucu 2
> Tek bir SVG tagının kabulünden yürütme sonucu çıkarma.

> **Tip:** İpucu 3
> Animasyonla ilgili olayların hangi yaşam döngüsü anında geldiğine bak.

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

SVG kök, alt öğe, olay ve browser sonucu için dört aşamalı gözlem çizelgesi kur.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s5e150f0e6b6f.md) oku. Çözüm notunun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution okundu. Bağlı community medya başlıkları yalnız görüldü (4); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. SVG browser denemesi ve canlı arama isteği yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-some-svg-markup-allowed)
