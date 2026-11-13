---
id: ps-l9d9e1d7d40f8
title: Header Yansıması ile Tarayıcı Etkisini Ayırmak — Kademeli Rehber
tur: lab rehberi
seviye: practitioner
on_kosullar:
- PF08
- PF10
- A25-01
- A25-03
kaynaklar:
- https://portswigger.net/web-security/request-smuggling/exploiting/lab-deliver-reflected-xss
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF08](../temeller/ps-pf08.md), [PF10](../temeller/ps-pf10.md), [A25-01](../academy/ps-a25-01.md), [A25-03](../academy/ps-a25-03.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Header Yansıması ile Tarayıcı Etkisini Ayırmak — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** Exploiting HTTP request smuggling to deliver reflected XSS  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/request-smuggling/exploiting/lab-deliver-reflected-xss)

Kartta belirtilen User-Agent yansımasını sonraki simüle kullanıcının yanıtına taşıma ve onun tarayıcısında alert(1) çalıştırma hedeflerini ayrı kanıt kapıları olarak değerlendir.

Ön koşullar: [PF08 - HTTP Framing Bağlantı Ömrü ve Protokol Çevirisini Ayırmak](../temeller/ps-pf08.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md) · [A25-01 - HTTP Mesaj Sınırını Bayt Tüketimi ve Bağlantı Durumuyla Okumak](../academy/ps-a25-01.md) · [A25-03 - Ön Uç Kontrolleri İç Headerlar ve Yanıt Üretim Zinciri](../academy/ps-a25-03.md)

## Önce kendi modelini kur

1. User-Agent hangi HTML veya script bağlamında yansıyor?
2. Kendi değiştirilmiş headerına verilen yanıt ile başka kullanıcının aldığı yanıt nasıl ayrılır?
3. Metnin response’ta bulunması alert sentinel koşulunu karşılar mı?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Önce source ile çıktı bağlamını eşleştir.

> **Tip:** İpucu 2
> Yazıcı request’i ve yanıt tüketen aktör için farklı adlar kullan.

> **Tip:** İpucu 3
> Son doğrulama satırını response metninden değil tarayıcı yorumlamasından kur.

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

Lab kartındaki başlangıç koşulu ile son hedef arasına üç ayrı kanıt kapısı yerleştir. Her kapıda hangi gözlemin yeterli olmadığını yaz; keşif sorularındaki üç ayrımı kullan. Çözüm sayfasını açmadan bir negatif kontrol öner.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s9d9e1d7d40f8.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Yalnız kamu lab kartı üzerinden öğrenme planı hazırlanmıştır. Gerçek lab ortamı, hesap ve uygulama araçları bu görevde kullanılmadı; rehberdeki sorular çalıştırılmış test anlamına gelmez. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/request-smuggling/exploiting/lab-deliver-reflected-xss)
