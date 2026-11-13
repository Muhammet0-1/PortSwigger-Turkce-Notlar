---
id: ps-lbf1f340d66a8
title: Saklanabilirlik Koşulları ve İstemci Verisini İncelemek — Kademeli Rehber
tur: lab rehberi
seviye: expert
on_kosullar:
- A23-01
- A23-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-to-exploit-a-dom-vulnerability-via-a-cache-with-strict-cacheability-criteria
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A23-01](../academy/ps-a23-01.md), [A23-04](../academy/ps-a23-04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Saklanabilirlik Koşulları ve İstemci Verisini İncelemek — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** Web cache poisoning to exploit a DOM vulnerability via a cache with strict cacheability criteria  
**Zorluk:** EXPERT  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-to-exploit-a-dom-vulnerability-via-a-cache-with-strict-cacheability-criteria)

Kaynak kartı DOM tabanlı bir açık ile normalden sıkı cachelenebilirlik koşullarını birlikte verir. Hedef kullanıcı ana sayfayı yaklaşık dakikada bir ziyaret eder. Resmî son koşul, cache üzerinden taşınan yanıtın hedef tarayıcıda cookie metnini gösteren uyarı oluşturmasıdır; saklama kararı ile DOM etkisini ayrı izle.

Ön koşullar: [A23-01 - Cache Anahtarını Yanıt Üretimi ve Kullanıcılar Arası Dağıtımdan Ayırmak](../academy/ps-a23-01.md) · [A23-04 - Cache Zincirlerinde DOM Verisi CORS ve Birden Fazla Kayıt](../academy/ps-a23-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Her yanıt aynı saklanabilirlik politikasına mı sahip?
2. İlk ziyaret ile sonraki ziyaretin başlıkları nasıl farklı?
3. İstemci ek veriyi hangi şemayla alıp hangi API ile gösteriyor?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Başlangıç ve sonraki request-response çiftlerini yan yana koy.

> **Tip:** İpucu 2
> Saklama göstergesinden önce response koşullarını kontrol et.

> **Tip:** İpucu 3
> Verinin okunması ile DOM’a yazılmasını ayrı gözlemler olarak planla.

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

Yazıcı isteği, anahtar bileşenleri, temiz okuyucu isteği ve son yorumlayıcı için dört satırlı bir kanıt defteri hazırla. Her satırda hangi alternatif açıklamanın elendiğini belirt.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-sbf1f340d66a8.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Burp ve browser gözlemi yetkili lab çalışmasına aittir; bu görevde araç çalıştırma veya cache yazma yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-to-exploit-a-dom-vulnerability-via-a-cache-with-strict-cacheability-criteria)
