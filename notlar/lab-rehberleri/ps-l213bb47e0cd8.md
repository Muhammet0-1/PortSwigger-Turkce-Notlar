---
id: ps-l213bb47e0cd8
title: Query Değişikliğinin Cache Karşılığını İncelemek — Kademeli Rehber
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A23-01
- A23-05
- PF10
kaynaklar:
- https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-unkeyed-query
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A23-01](../academy/ps-a23-01.md), [A23-05](../academy/ps-a23-05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Query Değişikliğinin Cache Karşılığını İncelemek — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** Web cache poisoning via an unkeyed query string  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-unkeyed-query)

Bu lab query string’i cache anahtarının dışında tutar. Hedef kullanıcı ana sayfayı Chrome ile düzenli ziyaret eder. Kaynağın istediği sonuç, normal ana sayfa ziyaretinde sunulan cache yanıtının hedef tarayıcıda 1 değerini gösteren uyarı üretmesidir; yalnız özel query içeren kendi ziyaretin yeterli değildir.

Ön koşullar: [A23-01 - Cache Anahtarını Yanıt Üretimi ve Kullanıcılar Arası Dağıtımdan Ayırmak](../academy/ps-a23-01.md) · [A23-05 - Query Eleme Parameter Cloaking ve Fat GET Parser Farkları](../academy/ps-a23-05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Query değişirken yanıt neden aynı kalıyor olabilir?
2. Cache-buster gerçekten yeni kayıt yaratıyor mu?
3. Yansımanın origin’den mi kayıttan mı geldiğini nasıl ayırırsın?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> HIT ve MISS gözlemini değişken tablosuna ekle.

> **Tip:** İpucu 2
> İzolasyon alanının gerçekten keyed olduğunu kontrol et.

> **Tip:** İpucu 3
> Okuyucudan deneme girdisini kaldırıp aynı varyantı karşılaştır.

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

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s213bb47e0cd8.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Burp ve browser gözlemi yetkili lab çalışmasına aittir; bu görevde araç çalıştırma veya cache yazma yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/web-cache-poisoning/exploiting-implementation-flaws/lab-web-cache-poisoning-unkeyed-query)
