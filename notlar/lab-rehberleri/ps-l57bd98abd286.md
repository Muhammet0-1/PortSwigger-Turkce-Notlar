---
id: ps-l57bd98abd286
title: Oracle Labında Sürüm Bilgisinin Sonuç Kanalına Taşınması — Kademeli Rehber
tur: lab rehberi
seviye: practitioner
on_kosullar:
- PF07
- PF10
kaynaklar:
- https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-oracle
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF07](../temeller/ps-pf07.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Oracle Labında Sürüm Bilgisinin Sonuç Kanalına Taşınması — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** SQL injection attack, querying the database type and version on Oracle  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-oracle)

Ürün kategorisi filtresindeki SQL enjeksiyonu bağlamında Oracle veritabanının sürüm metninin uygulama yanıtında gösterilmesi istenir.

Ön koşullar: [PF07 - SQL Veritabanında Yapı Değer ve Yetkiyi Ayırmak](../temeller/ps-pf07.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Kategori filtresinin döndürdüğü görünür sonuç ile sürüm bilgisinin kaynağı nasıl ayrılır?
2. Kaynak Hint bölümünün lab ortamına özgü SQL lehçesi uyarısı neden önemlidir?
3. Bir hata mesajındaki ürün adı ile sürüm metninin sonuçta görünmesi aynı kanıt mıdır?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Verinin nereden geldiği ile ekranda hangi yerde gösterildiğini ayrı yaz.

> **Tip:** İpucu 2
> Hint, sorgunun tablo kaynağı koşuluna dikkat çeker; bunu bütün Oracle sürümlerine genelleme.

> **Tip:** İpucu 3
> Hedef sürümü tahmin etmek değil, kaynağı belli sürüm metninin görünmesidir.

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

Bir veritabanı ürün adının hata sayfasında görünmesi bu labın hedefini karşılar mı?

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s57bd98abd286.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (4); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Bu not yalnız kamu kaynağını yorumlar; Burp, lab oturumu, veri çıkarma veya giriş işlemi yürütülmedi. Çalıştırılabilir SQL, istek şablonu, parola ve otomasyon verilmez.  Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-oracle)
