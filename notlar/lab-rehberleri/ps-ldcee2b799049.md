---
id: ps-ldcee2b799049
title: HTTP Yanıtından Bağımsız Gözlem Tasarlamak — Kademeli Rehber
tur: lab rehberi
seviye: practitioner
on_kosullar:
- PF07
- PF07B
- PF10
kaynaklar:
- https://portswigger.net/web-security/os-command-injection/lab-blind-out-of-band
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF07](../temeller/ps-pf07.md), [PF07B](../temeller/ps-pf07b.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# HTTP Yanıtından Bağımsız Gözlem Tasarlamak — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** Blind OS command injection with out-of-band interaction  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/os-command-injection/lab-blind-out-of-band)

Resmî hedef, kör komut enjeksiyonundan Burp Collaborator’a bir DNS sorgusu oluşturulmasıdır. Kaynak yalnız varsayılan public Collaborator sunucusunu kabul eder; burada etkileşim adresi üretilmedi veya DNS sorgusu yapılmadı.

Ön koşullar: [PF07 - SQL Veritabanında Yapı Değer ve Yetkiyi Ayırmak](../temeller/ps-pf07.md) · [PF07B - Template ve Serialization Sınırlarını Okumak](../temeller/ps-pf07b.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Asenkron işte değişmeyen HTTP yanıtı hangi ihtimalleri açık bırakır?
2. DNS etkileşimini bu işleme bağlayan korelasyon kanıtı nedir?
3. Bir DNS sorgusu ile komut çıktısının ifşası aynı son koşul mu?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> İstek zamanı ile işin bitiş zamanını aynı varsayma.

> **Tip:** İpucu 2
> Kaynak kartındaki ağ ve gözlem hizmeti kısıtını önce kaydet.

> **Tip:** İpucu 3
> Callback kaynağı, korelasyon ve içerik için ayrı kanıt alanları tanımla.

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

Çözümü açmadan resmî son koşulu bir gözlem cümlesine çevir. Aşağıdaki sorulardan hareketle bir normal davranış kontrolü ve bir yanlış pozitif açıklaması yaz.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-sdcee2b799049.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Kamu eğitim kaynağına dayalı çalışma planıdır; komut, proxy isteği veya dış etkileşim çalıştırılmadı. Kaynak Note, platformun keyfî üçüncü taraf etkileşimini engellediğini ve lab için Burp Collaborator varsayılan public sunucusunun gerektiğini belirtir. Bu koşul üçüncü taraf hedef yetkisi değildir. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/os-command-injection/lab-blind-out-of-band)
