---
id: ps-l289e9d26ad4d
title: URL Kaynağından Belge Yazımına Veri Akışını Bulmak
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A15-04
- A15-05
- PF02
- PF05
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A15-04](../academy/ps-a15-04.md), [A15-05](../academy/ps-a15-05.md), [PF02](../temeller/ps-pf02.md), [PF05](../temeller/ps-pf05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# URL Kaynağından Belge Yazımına Veri Akışını Bulmak

## Lab kartı ve hedef

**Resmî başlık:** DOM XSS in document.write sink using source location.search  
**Zorluk:** APPRENTICE  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink)

Sunucu yanıtındaki yansımadan ayrı olarak tarayıcı JavaScript'inin URL query değerini `document.write` içine taşımasını izlemek.

Ön koşullar: [A15-04 - DOM XSS Source Sink Dönüşüm ve Canlı Tarayıcı Kanıtı](../academy/ps-a15-04.md) · [A15-05 - XSS HTML Öznitelik JavaScript ve Şablon Bağlamları](../academy/ps-a15-05.md) · [PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md) · [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. `location.search` içinden hangi parametre okunuyor?
2. `document.write` hangi HTML öğesini ve niteliğini oluşturuyor?
3. Nitelik kapanırsa parserın sonraki baytları hangi bağlamda okuması beklenir?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Benzersiz markerı query değerine koyup oluşan DOM'da ara.

> **Tip:** İpucu 2
> Markerın `img src` niteliği içinde kalıp kalmadığını incele.

> **Tip:** İpucu 3
> Sınır karakterleri HTML parsera ulaşırsa yeni öğe oluşabilir; bunu yalnız güvenli fixture'da doğrula.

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

URL query → JS string → `document.write` → HTML attribute → DOM öğesi zincirinde iki parser geçişini etiketle.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s289e9d26ad4d.md) oku. Çözüm notunun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution okundu. Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Bu taslak tarayıcıda URL açmadı veya `document.write` kodu çalıştırmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink)
