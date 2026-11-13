---
id: ps-l88d06afeee4f
title: Yorumdaki Form Alanı ile Gerçek Giriş Akışını Ayırmak
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A15-03
- A15-07
- PF05
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-capturing-passwords
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A15-03](../academy/ps-a15-03.md), [A15-07](../academy/ps-a15-07.md), [PF05](../temeller/ps-pf05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# Yorumdaki Form Alanı ile Gerçek Giriş Akışını Ayırmak

## Lab kartı ve hedef

**Resmî başlık:** Exploiting cross-site scripting to capture passwords  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-capturing-passwords)

Yorum içine eklenen alanların kullanıcı girişini ve değişim olayını nasıl yakalayabildiğini, otomatik cookie sızmasından farklı olarak açıklamak.

Ön koşullar: [A15-03 - Stored XSS Giriş Saklama Çıkış ve İkinci Aktör Zinciri](../academy/ps-a15-03.md) · [A15-07 - XSS Etkisi Oturum Verisi ve CSRF Koruması İlişkisi](../academy/ps-a15-07.md) · [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Yorumun içine eklenen inputlar sayfada nasıl görünür?
2. Veri gönderimi görüntülemede mi yoksa değer değişimi sonrası mı tetiklenir?
3. Alınan değerlerle kurban hesabına giriş ayrıca nasıl doğrulanır?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Kamu çözümünde iki input alanı ve password değişim olayı vardır.

> **Tip:** İpucu 2
> Sadece sayfa açılmasıyla parola oluşmaz; kullanıcı/otomatik doldurma davranışı gerekir.

> **Tip:** İpucu 3
> Bir dış HTTP etkileşimini geçerli hesap girişiyle karıştırma.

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

LAB_USERNAME/LAB_PASSWORD alanlarının render, doldurma, change olayı ve dış istek aşamalarını sırala.

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s88d06afeee4f.md) oku. Çözüm notunun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution okundu. Bağlı community medya başlıkları yalnız görüldü (3); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Gerçek credential, Collaborator alıcısı, yorum kaydı veya login kullanılmadı. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-capturing-passwords)
