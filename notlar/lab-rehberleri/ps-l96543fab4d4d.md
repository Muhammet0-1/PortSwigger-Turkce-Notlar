---
id: ps-l96543fab4d4d
title: Özel Java Nesnesinin Veri Akışını İncelemek — Kademeli Rehber
tur: lab rehberi
seviye: expert
on_kosullar:
- A21-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-developing-a-custom-gadget-chain-for-java-deserialization
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A21-04](../academy/ps-a21-04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Özel Java Nesnesinin Veri Akışını İncelemek — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** Developing a custom gadget chain for Java deserialization  
**Zorluk:** EXPERT  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-developing-a-custom-gadget-chain-for-java-deserialization)

Resmî kartın hedefi kaynak koduna erişip özel gadget zinciriyle yönetici parolasını elde etmek, yönetici hesabına giriş yapmak ve belirtilen eğitim kullanıcısını silmektir. Parola elde edilmedi; giriş veya hesap işlemi yapılmadı.

Ön koşullar: [A21-04 - Gadget Zincirinde Kaynak Kanca ve Sink Bağı](../academy/ps-a21-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Özel Java yükleme yolundaki dönüş tiplerini nasıl izlersin?
2. Kontrol ettiğin değer hangi güven sınırını geçiyor; bunu hangi gözlemle ayırabilirsin?
3. Tek değişkenli karşılaştırma ve etkisiz kontrolü nasıl kurarsın; resmî son durum hangisidir?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Önce normal akışın aktörünü ve girdisini kaydet.

> **Tip:** İpucu 2
> Kaynak sınıfın girişinden yan etkisine kadar çağrı koşullarını yaz.

> **Tip:** İpucu 3
> Kendi veri akışında eksik kalan bağı bul; gerekirse ayrı çözümdeki gerekçeyle karşılaştır.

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

Bir gözlemin hangi hipotezi destekleyeceğini ve hangi alternatif açıklamayı elemediğini yaz.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s96543fab4d4d.md) oku. Çözüm notunun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution okundu. Bağlı community medya başlıkları yalnız görüldü (2); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Kartın araç ve ortam koşullarını resmî sayfadan denetle; gerçek uygulama yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-developing-a-custom-gadget-chain-for-java-deserialization)
