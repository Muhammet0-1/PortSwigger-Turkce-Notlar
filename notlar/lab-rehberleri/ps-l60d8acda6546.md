---
id: ps-l60d8acda6546
title: Request Target ve Authority Yorumunu İncelemek — Kademeli Rehber
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A24-02
- PF10
kaynaklar:
- https://portswigger.net/web-security/host-header/exploiting/lab-host-header-ssrf-via-flawed-request-parsing
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A24-02](../academy/ps-a24-02.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Request Target ve Authority Yorumunu İncelemek — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** SSRF via flawed request parsing  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-ssrf-via-flawed-request-parsing)

Resmî kartın hedefi amaçlanan hostun ayrıştırılmasındaki kusur üzerinden labın belirttiği özel ağ aralığındaki yönetim paneline ulaşmak ve belirtilen eğitim kullanıcısını silmektir. Ağ isteği veya hesap işlemi yapılmadı.

Ön koşullar: [A24-02 - Host Doğrulamasında Parser ve Proxy Uyuşmazlığı](../academy/ps-a24-02.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. İstek hedefi hangi alanlarda temsil edilebilir?
2. Ret yanıtı doğrulayıcıdan mı routerdan mı geliyor?
3. İç paneli görmek ile form işlemini tamamlamak nasıl ayrılır?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Normal mesajın bütün hedef temsillerini çiz.

> **Tip:** İpucu 2
> Bir tüketicinin doğruladığı değer ile diğerinin kullandığı değeri ayrı kaydet.

> **Tip:** İpucu 3
> Timeoutu routing için yalnız aday sinyal olarak değerlendir.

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

İlk yanıt değişikliğinin neyi kanıtladığını, hangi alternatif açıklamayı elemediğini ve bir karşıörneği yaz.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s60d8acda6546.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (2); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Kartın araç ve ortam koşullarını resmî sayfadan kontrol et; bu görevde canlı uygulama yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-ssrf-via-flawed-request-parsing)
