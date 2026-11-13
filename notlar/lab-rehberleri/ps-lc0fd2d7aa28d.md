---
id: ps-lc0fd2d7aa28d
title: Yapılandırılmış Web Message Akışını İncelemek — Kademeli Rehber
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A19-02
- A19-05
- A19-07
- PF06
kaynaklar:
- https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-json-parse
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A19-02](../academy/ps-a19-02.md), [A19-05](../academy/ps-a19-05.md), [A19-07](../academy/ps-a19-07.md), [PF06](../temeller/ps-pf06.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Yapılandırılmış Web Message Akışını İncelemek — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** DOM XSS using web messages and JSON.parse  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-json-parse)

Yapılandırılmış bir mesajın alınması, yorumlanması, uygulama kararı ve gözlenen etkisi arasındaki sınırları çözüm ayrıntısını peşinen vermeden araştır.

Ön koşullar: [A19-02 - Web Message Kaynağında Origin, Veri Şeması ve Hedef Pencere](../academy/ps-a19-02.md) · [A19-05 - JavaScript Yürütme, document.domain ve DOM XSS Aile Sınırı](../academy/ps-a19-05.md) · [A19-07 - Yerel Dosya Yolu ve İstemci JSON Ayrıştırmasında Veri Sınırı](../academy/ps-a19-07.md) · [PF06 - Origin Site SOP CORS CSP ve postMessage Güven Sınırları](../temeller/ps-pf06.md)

## Önce kendi modelini kur

1. Normal yapılandırılmış mesajın alanları ve alan türleri nelerdir?
2. Bozuk veri ile geçerli fakat desteklenmeyen veri hangi aşamada ayrılıyor?
3. Mesaj göndereni ve içerik şemasını doğrulayan kontroller var mı?
4. Ayrıştırma başarısı, uygulama kararı, DOM durumu ve güvenlik etkisi nasıl ayrı kanıtlanır?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Normal mesajın yalnız alan adlarını, türlerini ve zararsız sonucunu kaydet.

> **Tip:** İpucu 2
> Önce bozuk yapı, sonra geçerli fakat bilinmeyen işlem değeriyle iki inert kontrol tasarla.

> **Tip:** İpucu 3
> Her denemede tek alanı değiştirerek ayrıştırma ile uygulama kararını birbirinden ayır.

> **Tip:** İpucu 4
> DOM durumundaki değişimi son güvenlik etkisi olarak kabul etmeden ayrı bir kapıda doğrula.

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

Ham girdi, yapı geçerliliği, şema kararı, uygulama etkisi ve son güvenlik sonucu için boş bir kanıt tablosu kur.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-sc0fd2d7aa28d.md) oku. Çözüm notunun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution okundu. Bağlı community medya başlıkları yalnız görüldü (2); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. DevTools ile handler/property değişimi incelenebilir; gerçek exploit mesajı veya teslim yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-json-parse)
