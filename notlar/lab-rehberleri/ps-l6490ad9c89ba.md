---
id: ps-l6490ad9c89ba
title: Çok Aşamalı Sayfa Durumunu İncelemek — Kademeli Rehber
tur: lab rehberi
seviye: expert
on_kosullar:
- A23-01
- A23-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-combining-vulnerabilities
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

# Çok Aşamalı Sayfa Durumunu İncelemek — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** Combining web cache poisoning vulnerabilities  
**Zorluk:** EXPERT  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-combining-vulnerabilities)

Bu lab birden çok davranışın zincirlenmesini gerektirir. Hedef kullanıcı ana sayfayı yaklaşık dakikada bir ziyaret eder ve başlangıç dili İngilizcedir. Kaynağın istediği sonuç, bu başlangıç durumundaki kullanıcının tarayıcısında cookie metnini gösteren uyarıdır; kendi seçtiğin farklı kullanıcı durumu tek başına hedefi temsil etmez.

Ön koşullar: [A23-01 - Cache Anahtarını Yanıt Üretimi ve Kullanıcılar Arası Dağıtımdan Ayırmak](../academy/ps-a23-01.md) · [A23-04 - Cache Zincirlerinde DOM Verisi CORS ve Birden Fazla Kayıt](../academy/ps-a23-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Kullanıcının başlangıç dili render yolunu değiştiriyor mu?
2. Dil seçimi hangi yönlendirme ve durum değişikliklerini oluşturuyor?
3. Birden fazla cache kaydının ömürleri nasıl ilişkilendirilmeli?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Normal dil değiştirme akışını önce sıraya koy.

> **Tip:** İpucu 2
> Her redirect response’un saklama koşulunu ayrı yaz.

> **Tip:** İpucu 3
> Son sayfanın hangi veri kaynağını tükettiğini ilk sayfadan bağımsız izle.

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

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s6490ad9c89ba.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Burp ve browser gözlemi yetkili lab çalışmasına aittir; bu görevde araç çalıştırma veya cache yazma yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-combining-vulnerabilities)
