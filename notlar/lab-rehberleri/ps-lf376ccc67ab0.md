---
id: ps-lf376ccc67ab0
title: MFA Aşamalarında Kullanıcı Bağını İzlemek — Kademeli Rehber
tur: lab rehberi
seviye: practitioner
on_kosullar:
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-broken-logic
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

# MFA Aşamalarında Kullanıcı Bağını İzlemek — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** 2FA broken logic  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-broken-logic)

Kartta öğrenenin kendi hesabı ve kendi ikinci faktör kanalı verilir; hedef lab kullanıcısının hesap sayfasına erişim istenir. Hedef kullanıcının kendisinin giriş başlatmayacağı açık Hint olarak belirtilir. Canlı giriş yapılmadı.

Ön koşullar: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. İlk ve ikinci faktörün aynı kullanıcı için doğrulandığı nasıl bağlanmalı?
2. Karttaki hedef kullanıcının giriş yapmaması challenge yaşam döngüsü açısından neyi değiştirir?
3. İkinci faktör ekranı, challenge üretimi ve hesap sayfası hangi ayrı durumları gösterir?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Her doğrulama aşamasının kullanıcı, işlem ve süre bağlarını ayrı yaz.

> **Tip:** İpucu 2
> Ara oturum ile tam hesap oturumunu aynı şey sayma.

> **Tip:** İpucu 3
> Kullanıcı hareketini varsaymadan her challenge’ın hangi olayla oluştuğunu modelle.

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

Alıştırma: kendi e-posta kutun erişilebilir, hedef kullanıcı yeni giriş yapmıyor. Kartta bilinen bu koşulları varsayımlardan ayır; hedef hesap sayfası için gereken son kanıtı tanımla.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-sf376ccc67ab0.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (0) öğretim kapsamına katılmadı. Bu rehber kamu lab kartından hareketle öğrenme soruları sunar; hesap girişi, canlı lab, tarama veya kimlik bilgisi denemesi yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-broken-logic)
