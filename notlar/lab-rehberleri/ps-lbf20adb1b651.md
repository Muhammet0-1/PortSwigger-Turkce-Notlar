---
id: ps-lbf20adb1b651
title: Hedefli Taramada İstek Seçimi ve Zaman Bütçesi — Kademeli Rehber
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A31-03
- PF10
kaynaklar:
- https://portswigger.net/web-security/essential-skills/using-burp-scanner-during-manual-testing/lab-discovering-vulnerabilities-quickly-with-targeted-scanning
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A31-03](../academy/ps-a31-03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Hedefli Taramada İstek Seçimi ve Zaman Bütçesi — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** Discovering vulnerabilities quickly with targeted scanning  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/essential-skills/using-burp-scanner-during-manual-testing/lab-discovering-vulnerabilities-quickly-with-targeted-scanning)

Kaynak lab, sunucudaki belirtilen dosyanın içeriğine on dakika içinde ulaşmayı ister. Burada sayaç veya lab oturumu başlatılmadı.

Ön koşullar: [A31-03 - Manuel İncelemede Scanner İş Birimini ve Sonuç Sınırını Seçmek](../academy/ps-a31-03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. On dakikalık bütçede hangi normal istek en fazla ayırt edici bilgi sağlar?
2. Tam site taraması ile tek istek audit’i hangi farklı iş birimlerini kapsar?
3. Dosya içeriği iddiasını genel hata veya yansımadan nasıl ayırırsın?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Önce normal gezinmede seçilebilecek istekleri sırala.

> **Tip:** İpucu 2
> Bütçeyi tek hipoteze ayırmanın kaçıracağı kapsamı yaz.

> **Tip:** İpucu 3
> Kaynak adım adım çözüm vermiyor; bulunan sınıf için ilgili dersin kanıt ölçütlerine dön.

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

Otomatik bulgu bildirildiğinde neden labın tamamlandığını söyleyemezsin?

Önce kendi çıkarımını yaz; sonra [kaynak çözümünün sınırını](../kaynak-sinirlari/ps-sbf20adb1b651.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu. Kaynak adım adım çözüm sağlamıyor; çözüm tamamlanmış sayılmadı. Bağlı community medya başlıkları yalnız görüldü (0); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Kaynak Burp Scanner özelliklerini gerektirir. Araç sürümü/lisans koşulu kullanıcının ortamında ayrıca kontrol edilir; bu görevde tarama yapılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/essential-skills/using-burp-scanner-during-manual-testing/lab-discovering-vulnerabilities-quickly-with-targeted-scanning)
