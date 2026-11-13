---
id: ps-lc5149a9dcf57
title: JWT Açık Anahtar Adaylarını ve Kabul Kanıtını İncelemek
tur: lab rehberi
seviye: expert
on_kosullar:
- A27-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/jwt/algorithm-confusion/lab-jwt-authentication-bypass-via-algorithm-confusion-with-no-exposed-key
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A27-04](../academy/ps-a27-04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# JWT Açık Anahtar Adaylarını ve Kabul Kanıtını İncelemek

## Lab kartı ve hedef

**Resmî başlık:** JWT authentication bypass via algorithm confusion with no exposed key  
**Zorluk:** EXPERT  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/jwt/algorithm-confusion/lab-jwt-authentication-bypass-via-algorithm-confusion-with-no-exposed-key)

Resmî tamamlanma koşulu kaynakta tanımlanan yönetici paneline erişim ve belirtilen kullanıcı silme işlemidir. Bu not yalnız kaynak açıklamasıdır; gerçek hesap veya veri değiştirilmedi.

Ön koşullar: [A27-04 - JWT Algoritma Karışıklığında Anahtar Türü ve Bayt Eşitliği](../academy/ps-a27-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Public key endpointi olmaması hangi iddiayı destekler?
2. Birden fazla aday arasındaki kabul nasıl ayırt edilir?
3. Araç çıktısındaki key ve token neden ayrı tutulmalıdır?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Önce iki kaydın farklı ve geçerli olduğunu modelle.

> **Tip:** İpucu 2
> Aday sayısını gerçek key sayısı gibi yorumlama.

> **Tip:** İpucu 3
> Kaynak Hint ve çıktı artefakt türlerini ayrı kaydet.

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

Aday üretme, gösterim seçme ve son yetki etkisini ayrı kapılarla çiz.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-sc5149a9dcf57.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (8); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Kaynak JWT gösterimini ve HTTP sonucunu karşılaştıran araç akışı kullanır; kurulum veya yürütme burada yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/jwt/algorithm-confusion/lab-jwt-authentication-bypass-via-algorithm-confusion-with-no-exposed-key)
