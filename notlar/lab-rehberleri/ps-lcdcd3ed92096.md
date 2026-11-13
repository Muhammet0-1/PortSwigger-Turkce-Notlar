---
id: ps-lcdcd3ed92096
title: JWT Kabul Politikasının Sınırlarını İncelemek
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A27-02
- PF10
kaynaklar:
- https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-flawed-signature-verification
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A27-02](../academy/ps-a27-02.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# JWT Kabul Politikasının Sınırlarını İncelemek

## Lab kartı ve hedef

**Resmî başlık:** JWT authentication bypass via flawed signature verification  
**Zorluk:** APPRENTICE  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-flawed-signature-verification)

Resmî tamamlanma koşulu kaynakta tanımlanan yönetici paneline erişim ve belirtilen kullanıcı silme işlemidir. Bu not yalnız kaynak açıklamasıdır; gerçek hesap veya veri değiştirilmedi.

Ön koşullar: [A27-02 - JWT İmza Atlaması ile Zayıf HMAC Anahtarını Birbirinden Ayırmak](../academy/ps-a27-02.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Algoritma seçiminin otoritesi hangi taraftadır?
2. Token biçimi ile imza zorunluluğu aynı kontrol müdür?
3. Başarılı parse sonrası hangi güvenlik kararları kalır?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Normal biçimin bileşenlerini adlandır.

> **Tip:** İpucu 2
> Kabul politikasını server açısından yaz.

> **Tip:** İpucu 3
> Korunan işlemin son sonucunu ayrı gözlem olarak düşün.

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

Biçimsel kabul ve authentication kabulü için ayrı kurallar yaz.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-scdcd3ed92096.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (5); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Kaynak JWT gösterimini ve HTTP sonucunu karşılaştıran araç akışı kullanır; kurulum veya yürütme burada yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/jwt/lab-jwt-authentication-bypass-via-flawed-signature-verification)
