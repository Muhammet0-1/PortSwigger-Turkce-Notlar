---
id: ps-l416bae99bd8e
title: İki Faktörlü Girişin Korunan Sayfa Koşulunu İncelemek — Kademeli Rehber
tur: lab rehberi
seviye: apprentice
on_kosullar:
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass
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

# İki Faktörlü Girişin Korunan Sayfa Koşulunu İncelemek — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** 2FA simple bypass  
**Zorluk:** APPRENTICE  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass)

Kartta hedef lab hesabının birinci faktör bilgisi verilir, ikinci faktör kodu verilmez. Resmî hedef ikinci faktör tamamlanmadan bu hesabın hesap sayfasına erişimdir; burada giriş yapılmadı.

Ön koşullar: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Birinci faktör tamamlanınca oturum hangi doğrulama seviyesinde olmalı?
2. İkinci faktör ekranı ile korunan sayfa aynı güvenlik kontrolünü mü uygular?
3. Karttaki hesabın verisini görmek ile yalnız bir sayfa başlığı görmek nasıl ayrılır?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Akışı anonim, kısmen doğrulanmış ve tam doğrulanmış durumlara böl.

> **Tip:** İpucu 2
> Korunan veriyi sunan bileşenin hangi durumu beklemesi gerektiğini yaz.

> **Tip:** İpucu 3
> Arayüz davranışı yerine sunucu tarafından seçilen kullanıcıyı ve erişilebilir veriyi değerlendir.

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

Alıştırma: birinci faktör kanıtı verilmiş fakat ikinci faktör kodu bilinmiyor. Kartın başlangıç yeteneğini ve hesap sayfası son koşulunu ayrı yaz; ekran başlığının neden yeterli olmadığını açıkla.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s416bae99bd8e.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (0) öğretim kapsamına katılmadı. Bu rehber kamu lab kartından hareketle öğrenme soruları sunar; hesap girişi, canlı lab, tarama veya kimlik bilgisi denemesi yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass)
