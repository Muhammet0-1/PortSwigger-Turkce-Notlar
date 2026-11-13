---
id: ps-l5fd04f9ae4f3
title: Ürün Sonucundan Hesap Tablosuna Yetki Sınırı — Kademeli Rehber
tur: lab rehberi
seviye: practitioner
on_kosullar:
- PF07
- PF10
- PF03
kaynaklar:
- https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-data-from-other-tables
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF07](../temeller/ps-pf07.md), [PF10](../temeller/ps-pf10.md), [PF03](../temeller/ps-pf03.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Ürün Sonucundan Hesap Tablosuna Yetki Sınırı — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** SQL injection UNION attack, retrieving data from other tables  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-data-from-other-tables)

Kategori filtresi üzerinden tüm kullanıcı adı ve parola kayıtlarının alınması ve bu bilgilerle belirtilen yönetici hesabında oturum açılması kaynak labın hedefidir. Kayıt değerleri nota alınmaz.

Ön koşullar: [PF07 - SQL Veritabanında Yapı Değer ve Yetkiyi Ayırmak](../temeller/ps-pf07.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md) · [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md)

## Önce kendi modelini kur

1. Kartın baştan açıkladığı hesap tablosu yapısı hangi belirsizliği kaldırır?
2. Ürün işlevinin veritabanı rolü neden hesap verisini okuyamamalıdır?
3. Credential görünmesi ile yönetici oturumunun açılması aynı son koşul mudur?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Bilinen şemayla bilinmeyen veriyi ayrı yaz.

> **Tip:** İpucu 2
> Ürün yanıtının iş amacı ile hesap verisinin hassasiyetini karşılaştır.

> **Tip:** İpucu 3
> Son kontrolü yalnız veri satırı değil, belirtilen hesabın kimlik sonucu olarak tanımla.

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

Kartın tablo adlarını baştan vermesi hangi başarı iddiasını sınırlar?

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s5fd04f9ae4f3.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (4); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Bu not yalnız kamu kaynağını yorumlar; Burp, lab oturumu, veri çıkarma veya giriş işlemi yürütülmedi. Çalıştırılabilir SQL, istek şablonu, parola ve otomasyon verilmez.  Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-data-from-other-tables)
