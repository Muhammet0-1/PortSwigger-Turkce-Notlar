---
id: ps-l9dc2eadb6393
title: Küçük Yanıt Farklarının Anlamını Karşılaştırmak — Kademeli Rehber
tur: lab rehberi
seviye: practitioner
on_kosullar:
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Küçük Yanıt Farklarının Anlamını Karşılaştırmak — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** Username enumeration via subtly different responses  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses)

Resmî lab geçerli kullanıcı adını belirlemeyi, parola kanıtı üzerinden o kullanıcı olarak giriş yapmayı ve hesap sayfasını açmayı ister. Aday listeler ve deneme otomasyonu bu notta yoktur.

Ön koşullar: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Ekranda aynı görünen hata mesajlarının ham gösterimi aynı mı?
2. Dinamik bir değerle hesap-varlığına bağlı farkı nasıl ayırırsın?
3. Biçim farkı giderildiğinde parola doğrulama denetimi kendiliğinden güçlenir mi?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Yanıtın yalnız anlamına değil gösterim sözleşmesine de bak.

> **Tip:** İpucu 2
> Karşılaştırma alanını dar tanımla ve değişken içeriği ayrı kaydet.

> **Tip:** İpucu 3
> Kullanıcı bilgisi sızıntısını son hesap yetkisinden bağımsız sınıflandır.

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

Alıştırma: iki başarısız girişin görünümü benzer. Karşılaştırılacak gözlem alanlarını ve son hesap erişimi için ayrıca gereken kanıtı yaz; belirli bir fark bulunduğunu varsayma.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s9dc2eadb6393.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (0) öğretim kapsamına katılmadı. Bu rehber kamu lab kartından hareketle öğrenme soruları sunar; hesap girişi, canlı lab, tarama veya kimlik bilgisi denemesi yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses)
