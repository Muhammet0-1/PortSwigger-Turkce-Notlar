---
id: ps-lfc9a4fca700d
title: Browser ve Araç Desync Sonuçlarını Ayrı Doğrulamak — Kademeli Rehber
tur: lab rehberi
seviye: expert
on_kosullar:
- PF08
- PF10
- A25-01
- A25-10
kaynaklar:
- https://portswigger.net/web-security/request-smuggling/browser/client-side-desync/lab-client-side-desync
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF08](../temeller/ps-pf08.md), [PF10](../temeller/ps-pf10.md), [A25-01](../academy/ps-a25-01.md), [A25-10](../academy/ps-a25-10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Browser ve Araç Desync Sonuçlarını Ayrı Doğrulamak — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** Client-side desync  
**Zorluk:** EXPERT  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/request-smuggling/browser/client-side-desync/lab-client-side-desync)

Kartın hedeflerini ayır: araçta ve proxy’siz browser’da desync, metin saklama işlevi, cross-domain istek dizisiyle simüle kullanıcının session cookie’sinin açığa çıkması ve bu cookie ile hesabına erişim. Bir aşamayı diğerinin yerine kullanma.

Ön koşullar: [PF08 - HTTP Framing Bağlantı Ömrü ve Protokol Çevirisini Ayırmak](../temeller/ps-pf08.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md) · [A25-01 - HTTP Mesaj Sınırını Bayt Tüketimi ve Bağlantı Durumuyla Okumak](../academy/ps-a25-01.md) · [A25-10 - Client Side Desync İçin Browser Bağlantı ve Cache Koşulları](../academy/ps-a25-10.md)

## Önce kendi modelini kur

1. Burp’ta görülen body-ignore etkisi proxy’siz browser’da hangi farklı koşullara bağlı?
2. Kartın metin saklama aşamasında kendi takip isteğini başka aktörün isteğinden nasıl ayırırsın?
3. CORS hatası, yorumda veri görünmesi ve hesap erişimi hangi farklı kanıt kapılarıdır?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Gerçek protokol ve bağlantı havuzunu araç adına göre varsayma.

> **Tip:** İpucu 2
> Önce kendi kontrollü isteğinin saklanmasını düşün; actor sınırını sonra ekle.

> **Tip:** İpucu 3
> Browser gönderim yeteneği ile response okuma yetkisini birbirinden ayır.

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

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-sfc9a4fca700d.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (2); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Yalnız kamu lab kartı üzerinden öğrenme planı hazırlanmıştır. Gerçek lab ortamı, hesap ve uygulama araçları bu görevde kullanılmadı; rehberdeki sorular çalıştırılmış test anlamına gelmez. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/request-smuggling/browser/client-side-desync/lab-client-side-desync)
