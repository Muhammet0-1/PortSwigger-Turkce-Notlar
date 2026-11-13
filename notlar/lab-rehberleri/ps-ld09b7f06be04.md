---
id: ps-ld09b7f06be04
title: Kullanıcı Varyantının Cache Etkisini İncelemek — Kademeli Rehber
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A23-01
- A23-03
- PF10
kaynaklar:
- https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-targeted-using-an-unknown-header
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A23-01](../academy/ps-a23-01.md), [A23-03](../academy/ps-a23-03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Kullanıcı Varyantının Cache Etkisini İncelemek — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** Targeted web cache poisoning using an unknown header  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-targeted-using-an-unknown-header)

Hedef kullanıcı yazılan yorumları görür; lab yalnız belirli bir kullanıcı alt kümesine sunulan cache varyantını etkilemeyi ister. Resmî son koşul, doğru alt kümedeki hedefin tarayıcısında cookie metnini gösteren uyarıdır. Kendi tarayıcının etkilenmesi hedef varyantının da etkilendiğini kanıtlamaz.

Ön koşullar: [A23-01 - Cache Anahtarını Yanıt Üretimi ve Kullanıcılar Arası Dağıtımdan Ayırmak](../academy/ps-a23-01.md) · [A23-03 - Header Cookie ve Resource Import Üzerinden Cache Tasarım Hataları](../academy/ps-a23-03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Yanıtta hangi varyant başlıkları belirtiliyor?
2. Kendi tarayıcı gözlemi başka kullanıcının anahtarını temsil ediyor mu?
3. Normal HTML özellikleri hangi dış istekleri oluşturuyor?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Vary ve request headerlarını eşleştir.

> **Tip:** İpucu 2
> Her okuyucunun seçtiği varyantı ayrı adlandır.

> **Tip:** İpucu 3
> Sonucu yalnız aynı varyanttaki temiz okuyucuyla karşılaştır.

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

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-sd09b7f06be04.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Burp ve browser gözlemi yetkili lab çalışmasına aittir; bu görevde araç çalıştırma veya cache yazma yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-targeted-using-an-unknown-header)
