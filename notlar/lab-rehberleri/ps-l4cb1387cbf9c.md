---
id: ps-l4cb1387cbf9c
title: OAuth Callback Kabulünü İncelemek
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A26-03
- PF10
kaynaklar:
- https://portswigger.net/web-security/oauth/lab-oauth-account-hijacking-via-redirect-uri
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A26-03](../academy/ps-a26-03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# OAuth Callback Kabulünü İncelemek

## Lab kartı ve hedef

**Resmî başlık:** OAuth account hijacking via redirect_uri  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/oauth/lab-oauth-account-hijacking-via-redirect-uri)

Resmî hedef yöneticiye ait authorization code üzerinden hesabına erişip kaynakta belirtilen kullanıcı silme koşulunu tamamlamaktır; burada yalnız kamu açıklaması işlendi.

Ön koşullar: [A26-03 - OAuth Callback Hedefi ve Code Token Sızıntı Zincirleri](../academy/ps-a26-03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Code hangi tarafa yönlendirilir?
2. Callback kabulü ile code değişimi aynı kontrol müdür?
3. Code ömrü son hesap sonucunu nasıl etkiler?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Normal callback değerini kayıtlı client rolüyle ilişkilendir.

> **Tip:** İpucu 2
> Authorization cevabı ile client işlemini ayrı kayıtlar olarak tut.

> **Tip:** İpucu 3
> Her artefaktın sahibi ve ömrünü son kimlikle karşılaştır.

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

Callback kabulü, artefakt görünürlüğü ve hesap etkisi için ayrı kanıt ölçütleri yaz.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s4cb1387cbf9c.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (0); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Kaynak sayfa browser ve HTTP akışı incelemesi gerektirir; bu not araç kurulumu veya canlı çalışma sonucu değildir. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/oauth/lab-oauth-account-hijacking-via-redirect-uri)
