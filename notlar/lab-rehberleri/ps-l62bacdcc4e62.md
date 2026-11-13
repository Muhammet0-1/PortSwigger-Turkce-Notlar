---
id: ps-l62bacdcc4e62
title: Yönetim Panelinin Erişim Kararını İncelemek — Kademeli Rehber
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A24-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/host-header/exploiting/lab-host-header-authentication-bypass
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A24-04](../academy/ps-a24-04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Yönetim Panelinin Erişim Kararını İncelemek — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** Host header authentication bypass  
**Zorluk:** APPRENTICE  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-authentication-bypass)

Resmî kartın hedefi Host verisiyle ilişkilendirilen erişim kararını aşarak yönetim paneline girmek ve belirtilen eğitim kullanıcısını silmektir. Panel erişimi veya kullanıcı silme yapılmadı.

Ön koşullar: [A24-04 - Host Kaynağından Cache İçerik ve Erişim Kontrolüne](../academy/ps-a24-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Normal kullanıcı paneli görebiliyor mu?
2. Uygulamanın ret açıklaması hangi güven varsayımını bildiriyor?
3. Panel görünümü ile hesap eylemi için aynı kontrol mü uygulanıyor?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Önce public sayfa ve korunan sayfanın baseline yanıtlarını karşılaştır.

> **Tip:** İpucu 2
> Kimlik, bağlantı kaynağı ve request alanlarının hangisinin gerçekten doğrulandığını ayır.

> **Tip:** İpucu 3
> Sonucun yalnız görünüm değişimi olmadığını nasıl göstereceğini planla.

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

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s62bacdcc4e62.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (2); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Kartın araç ve ortam koşullarını resmî sayfadan kontrol et; bu görevde canlı uygulama yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-authentication-bypass)
