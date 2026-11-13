---
id: ps-lcfb8a5a3a568
title: Mesajdan Navigasyona Giden Kararı İncelemek — Kademeli Rehber
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A19-02
- A19-03
- A19-05
- PF06
kaynaklar:
- https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-a-javascript-url
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A19-02](../academy/ps-a19-02.md), [A19-03](../academy/ps-a19-03.md), [A19-05](../academy/ps-a19-05.md), [PF06](../temeller/ps-pf06.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Mesajdan Navigasyona Giden Kararı İncelemek — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** DOM XSS using web messages and a JavaScript URL  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-a-javascript-url)

Mesajın alınmasından gözlenen browser davranışına uzanan akışı, kabul kararı ve son etkiyi birbirine karıştırmadan tarafsız biçimde araştır.

Ön koşullar: [A19-02 - Web Message Kaynağında Origin, Veri Şeması ve Hedef Pencere](../academy/ps-a19-02.md) · [A19-03 - DOM Yönlendirme ve Bağlantı Hedeflerinde URL Güven Sınırı](../academy/ps-a19-03.md) · [A19-05 - JavaScript Yürütme, document.domain ve DOM XSS Aile Sınırı](../academy/ps-a19-05.md) · [PF06 - Origin Site SOP CORS CSP ve postMessage Güven Sınırları](../temeller/ps-pf06.md)

## Önce kendi modelini kur

1. Normal uygulama mesajının biçimi ve zararsız sonucu nedir?
2. Olay nesnesindeki hangi alanlar güven sınırından önce doğrulanıyor?
3. Tek bir boyutu değiştirilen zararsız girdilerden hangileri kabul veya reddediliyor?
4. Mesajın alınması, bir karar verilmesi, navigasyon ve kod yürütme nasıl ayrı kanıtlanır?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Önce normal uygulama mesajını ve yalnız olay metadatasını kaydederek baseline oluştur.

> **Tip:** İpucu 2
> Girdinin bir boyutunu her denemede değiştir; kabul kararını son etkiden ayrı gözle.

> **Tip:** İpucu 3
> Ham değer, tarayıcının yorumladığı değer, karar ve etki için ayrı sütunlar kullan.

> **Tip:** İpucu 4
> Çalıştırılabilir bir değer kurmadan önce inert hedeflerle kabul kümesinin sınırını çıkar.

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

Normal ve inert varyantlar için olay metadatası, ham değer, karar, browser davranışı ve etki sütunlarıyla boş bir karşılaştırma matrisi hazırla.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-scfb8a5a3a568.md) oku. Çözüm notunun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution okundu. Bağlı community medya başlıkları yalnız görüldü (0); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. String kontrolü statik okunabilir; browser scheme davranışı ve final sentinel yalnız yetkili labda doğrulanmalıdır. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-a-javascript-url)
