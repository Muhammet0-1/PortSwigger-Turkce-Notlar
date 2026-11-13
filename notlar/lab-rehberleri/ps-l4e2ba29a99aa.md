---
id: ps-l4e2ba29a99aa
title: Katmanların Hangi Yönetim Yolunu Yetkilendirdiğini Karşılaştırmak
tur: lab rehberi
seviye: practitioner
on_kosullar:
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/access-control/lab-url-based-access-control-can-be-circumvented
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

# Katmanların Hangi Yönetim Yolunu Yetkilendirdiğini Karşılaştırmak

## Lab kartı ve hedef

**Resmî başlık:** URL-based access control can be circumvented  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/access-control/lab-url-based-access-control-can-be-circumvented)

Resmî kartın hedefi ön katmanın URL engeline rağmen yönetim paneline erişmek ve belirtilen eğitim kullanıcısını silmektir. Yönetim isteği veya hesap işlemi yapılmadı.

Ön koşullar: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Kart ön katman ile backend için hangi farklı rolleri tanımlıyor?
2. Görünen URL ile işlenen kaynak hangi durumda ayrı olabilir?
3. Panel okuma ve kullanıcı silme için her katmanda hangi karar beklenir?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Aynı isteğin her bileşen tarafından nasıl hedef seçtiğini şemalaştır.

> **Tip:** İpucu 2
> Bir ret yanıtını bütün katmanların aynı kararı verdiği kanıtı sayma.

> **Tip:** İpucu 3
> Yetkiyi yalnız yönlendirme sonucuna değil son yönetim operasyonuna bağla.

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

Bir katmanın doğruladığı URL ile başka katmanın kullandığı route farklıysa doğru görünen bir filtre neden yetersiz kalır?

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s4e2ba29a99aa.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Kamu kartı ve kaynak metin okundu. Burada tarayıcı/Burp çalıştırılmadı; canlı lab, hesap veya veri işlemi yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/access-control/lab-url-based-access-control-can-be-circumvented)
