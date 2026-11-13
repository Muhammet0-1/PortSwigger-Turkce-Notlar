---
id: ps-l533a0de0a7f5
title: Bilinmeyen Motorda Kanıtları Daraltmak — Kademeli Rehber
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A22-03
- PF10
kaynaklar:
- https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-in-an-unknown-language-with-a-documented-exploit
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A22-03](../academy/ps-a22-03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Bilinmeyen Motorda Kanıtları Daraltmak — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** Server-side template injection in an unknown language with a documented exploit  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-in-an-unknown-language-with-a-documented-exploit)

Resmî kartın hedefi template motorunu belirlemek, belgelenmiş bir zincirle kod yürütme sağlamak ve belirtilen eğitim dosyasını silmektir. Zincir veya dosya işlemi yapılmadı.

Ön koşullar: [A22-03 - Template Belgelerinden Scope ve Nesne Yetkisine](../academy/ps-a22-03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Bilinmeyen motor için hangi gözlem alternatif adayları gerçekten eler?
2. Değerlendirmenin sunucuda yapıldığını hangi karşılaştırma gösterir?
3. Kontrol ettiğin veri ile son yetki arasında hangi bağ henüz kanıtlanmadı?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Normal render akışını ve aktörü kaydet.

> **Tip:** İpucu 2
> Tek hata veya aritmetik sonuçla motor ve sürüm hakkında kesin hüküm verme.

> **Tip:** İpucu 3
> Motor ve bağlam hipotezini tek örnek yerine karşıörneklerle daralt.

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

Ara gözlem ile resmî son durum arasındaki eksik kanıtı ve bir karşıörneği açıklayın.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s533a0de0a7f5.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (2); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Resmî kartın araç ve ortam koşullarını kontrol et; burada canlı uygulama yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-in-an-unknown-language-with-a-documented-exploit)
