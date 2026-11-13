---
id: ps-lcb450477cb6d
title: Tahmin Edilemez Hesap Kimliği ve Sahiplik Politikasını İncelemek
tur: lab rehberi
seviye: apprentice
on_kosullar:
- PF03
- PF09
- PF10
kaynaklar:
- https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF03](../temeller/ps-pf03.md), [PF09](../temeller/ps-pf09.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Tahmin Edilemez Hesap Kimliği ve Sahiplik Politikasını İncelemek

## Lab kartı ve hedef

**Resmî başlık:** User ID controlled by request parameter, with unpredictable user IDs  
**Zorluk:** APPRENTICE  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids)

Resmî kartın hedefi belirtilen eğitim kullanıcısının GUID kimliğini bulmak, ardından o hesabın API anahtarını elde edip çözüm olarak sunmaktır. Kimlik araması veya anahtar alma yapılmadı.

Ön koşullar: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF09 - API ve GraphQL Sözleşmesini Veri Akışıyla Okumak](../temeller/ps-pf09.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Kartın GUID şartı referans keşfini mi, erişim politikasını mı değiştirir?
2. Bir hesapla ilişkili public ve private verinin sınırı nasıl tanımlanır?
3. Kimliği öğrenmek ile API anahtarını okumak hangi farklı iddialardır?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Tahmin edilemezliği bir yetki belgesi gibi değerlendirme.

> **Tip:** İpucu 2
> Uygulamadaki kullanıcı–içerik ilişkilerini genel veri modeli olarak düşün.

> **Tip:** İpucu 3
> Normal aktörün özel hedef hesaba erişim hakkını kimliğin biçiminden bağımsız sorgula.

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

Public bir nesne kimliğinin öğrenilmesi güvenli tasarımda neden özel hesap verisine erişim izni doğurmaz?

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-scb450477cb6d.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Kamu kartı ve kaynak metin okundu. Burada tarayıcı/Burp çalıştırılmadı; canlı lab, hesap veya veri işlemi yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids)
