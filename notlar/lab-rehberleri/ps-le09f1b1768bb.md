---
id: ps-le09f1b1768bb
title: Asenkron Dış Kanalda Veri ve Hesap Etkisini Ayırmak — Kademeli Rehber
tur: lab rehberi
seviye: practitioner
on_kosullar:
- PF07
- PF10
- PF03
kaynaklar:
- https://portswigger.net/web-security/sql-injection/blind/lab-out-of-band-data-exfiltration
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

# Asenkron Dış Kanalda Veri ve Hesap Etkisini Ayırmak — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** Blind SQL injection with out-of-band data exfiltration  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/sql-injection/blind/lab-out-of-band-data-exfiltration)

Analitik izleme cookie’sinin asenkron sorguda kullanıldığı labda belirtilen yönetici hesabının parolasının dış kanal üzerinden öğrenilmesi ve ardından o hesapla giriş yapılması istenir. Hassas değer ve etkileşim adresi saklanmaz.

Ön koşullar: [PF07 - SQL Veritabanında Yapı Değer ve Yetkiyi Ayırmak](../temeller/ps-pf07.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md) · [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md)

## Önce kendi modelini kur

1. Dış etkileşimin oluşması ile o etkileşimin hesap verisi taşıması hangi ayrı iddialardır?
2. Asenkron çalışma, hemen kayıt görülmemesinin yorumunu nasıl değiştirir?
3. Parola ifşası ile belirtilen yönetici oturumu için hangi ayrı sonuçlar gerekir?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Etkileşimin zamanı, kaynağı ve içerik türünü aynı kanıt alanında birleştirme.

> **Tip:** İpucu 2
> Kaynak Note yalnız Burp Collaborator’ın varsayılan kamu sunucusunun kullanılabileceğini belirtir.

> **Tip:** İpucu 3
> Kaynak kartının son koşulu hesap girişidir; yalnız callback bulunması yeterli değildir.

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

Dış etkileşim gözlendi ama hesap girişi yok; hangi sonuçlar yazılabilir?

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-se09f1b1768bb.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Bu not yalnız kamu kaynağını yorumlar; Burp, lab oturumu, veri çıkarma veya giriş işlemi yürütülmedi. Çalıştırılabilir SQL, istek şablonu, parola ve otomasyon verilmez. Kamu çözümü Burp Suite Professional ve Collaborator kullanır. Araç/lisans ortamı bu görevde kurulmadı; etkileşim, polling veya giriş işlemi yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/sql-injection/blind/lab-out-of-band-data-exfiltration)
