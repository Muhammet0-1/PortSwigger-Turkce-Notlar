---
id: ps-ld655f5ef50f9
title: Farklı Giriş Yanıtlarının Ne Söylediğini İncelemek — Kademeli Rehber
tur: lab rehberi
seviye: apprentice
on_kosullar:
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Farklı Giriş Yanıtlarının Ne Söylediğini İncelemek — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** Username enumeration via different responses  
**Zorluk:** APPRENTICE  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)

Resmî lab, geçerli kullanıcı adının belirlenmesi ve o kullanıcının parola kanıtı üzerinden giriş yapılarak hesap sayfasına erişilmesini ister. Bu not aday liste veya parola bulma işlemi içermez.

Ön koşullar: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Başarısız girişler dışarıya gerçekten aynı bilgi mi veriyor?
2. Yanıt boyundaki fark hangi içeriğin değişmesinden kaynaklanıyor?
3. Kullanıcı varlığı ile hesap sayfasına erişim hangi ayrı kanıtları gerektiriyor?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Önce normal başarısız sonucun metin, durum ve yönlendirme bileşenlerini ayır.

> **Tip:** İpucu 2
> Farklılığın anlamını incele; yalnız sayısal uzunluk etiketine güvenme.

> **Tip:** İpucu 3
> Karttaki hesap sayfası hedefini kullanıcı-varlığı sinyalinden ayrı tut.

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

Alıştırma: başarısız giriş yanıtı, kullanıcı varlığı ve hesap sayfasına erişim için üç ayrı kanıt kutusu çiz. Bir kutudaki gözlemin diğerlerini neden otomatik doldurmadığını açıkla.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-sd655f5ef50f9.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (0) öğretim kapsamına katılmadı. Bu rehber kamu lab kartından hareketle öğrenme soruları sunar; hesap girişi, canlı lab, tarama veya kimlik bilgisi denemesi yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)
