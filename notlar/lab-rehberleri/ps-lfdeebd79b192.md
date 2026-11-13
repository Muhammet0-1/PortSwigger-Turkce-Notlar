---
id: ps-lfdeebd79b192
title: JWT Uzak Anahtar Kaynağını İncelemek
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A27-03
- PF10
kaynaklar:
- https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-jku-header-injection
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A27-03](../academy/ps-a27-03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# JWT Uzak Anahtar Kaynağını İncelemek

## Lab kartı ve hedef

**Resmî başlık:** JWT authentication bypass via jku header injection  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-jku-header-injection)

Resmî tamamlanma koşulu kaynakta tanımlanan yönetici paneline erişim ve belirtilen kullanıcı silme işlemidir. Bu not yalnız kaynak açıklamasıdır; gerçek hesap veya veri değiştirilmedi.

Ön koşullar: [A27-03 - JWT Headerında Anahtar Kaynağı, URL ve Dosya Seçimi Sınırları](../academy/ps-a27-03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Key seti hangi güvenilir bağdan bulunur?
2. Fetch başarısı ve imza kabulü aynı mı?
3. Birden fazla key varsa seçim nasıl yapılır?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Ağ kaynağı ve kriptografik keyi ayrı kayıt et.

> **Tip:** İpucu 2
> Metadata kaynağını beklenen issuer ile karşılaştır.

> **Tip:** İpucu 3
> Son claimin iş etkisini başlangıçla karşılaştır.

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

URL kaynağı, key ID ve principal için bir güven tablosu oluştur.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-sfdeebd79b192.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (7); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Kaynak JWT gösterimini ve HTTP sonucunu karşılaştıran araç akışı kullanır; kurulum veya yürütme burada yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-jku-header-injection)
