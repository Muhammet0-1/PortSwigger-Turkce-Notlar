---
id: ps-lef9f4e22b51a
title: HTTP Alt Origin Güveni ile HTTPS API Okuma Zinciri
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A17-02
- A17-03
kaynaklar:
- https://portswigger.net/web-security/cors/lab-breaking-https-attack
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A17-02](../academy/ps-a17-02.md), [A17-03](../academy/ps-a17-03.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# HTTP Alt Origin Güveni ile HTTPS API Okuma Zinciri

## Lab kartı ve hedef

**Resmî başlık:** CORS vulnerability with trusted insecure protocols  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/cors/lab-breaking-https-attack)

Güvenilen frontend'de kod yürütme ile CORS paylaşımını iki ayrı halka olarak ilişkilendirmek. Ön koşul [A17-02 - CORS Yanıt Okuma Cookie ve Preflight Deneyi](../academy/ps-a17-02.md) ve [A17-03 - CORS Origin Politikasında Güven Zinciri ve Düzeltme](../academy/ps-a17-03.md). Kendi tablonu response okuma, credential koşulu ve server iş kararı olarak üçe ayır.

## Çözüme bakmadan cevapla

1. API hangi scheme/host origin'lerine güveniyor?
2. Güvenilen HTTP sayfasında kod etkisi nereden geliyor?
3. Bu senaryo TLS şifrelemesini gerçekten kırıyor mu?

## Deney taslağı

Baseline normal eğitim hesabının akışıdır. Değişen origin ve aynı kalan endpoint, metot ve hesap koşullarını açık yaz. Header gözlemi ile browser'daki body erişimini ayrı kaydet. Gerçek API key, cookie veya parola değerini kalıcı nota koyma; yalnız hangi alanın hangi aktöre ait olduğunu belirt.

İlk hedef mekanizmayı açıklamaktır. Bir 200 response, bir ACAO başlığı veya bir başarılı XSS göstergesi bütün zinciri tek başına kapatmaz. Başarısız gözlemde önce hangi halkanın sınandığını belirle; farklı tekniğe rastgele geçme.

## Artan ipuçları

> **Tip:** İpucu 1
> Hesap AJAX kaynağının origin politikasını normal akıştan çıkar.

> **Tip:** İpucu 2
> Ürün sayfasındaki başka işlevlerin hangi origin'de açıldığına bak.

> **Tip:** İpucu 3
> Labın açıklaması MITM yapılamadığını söylüyor; gerekli script bağlamı için başka kaynak kanıtı gerekir.

## Alıştırma ve ayrı çözüm

XSS düzeltildi, fakat API bütün HTTP alt origin'lere güvenmeye devam ediyor. Politika tasarımı tamam mı?

Kendi gerekçeni yazdıktan sonra [Açıklamalı çözüm ve alıştırma cevabı](../kaynak-cozumleri/ps-sef9f4e22b51a.md). Burp Community/Professional ile manuel history/Repeater incelemesi mümkündür; Browser sonucu ayrı kanıttır ve Scanner zorunlu değildir.

## Durum

Kamu giriş/çözüm metni okundu; rehber yazıldı. Canlı lab doğrulanmadı. A17-02'deki yerel 12 test bu labın çözülmesi değildir. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor. Bu rehber dış hedefte işlem yapma yetkisi oluşturmaz.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cors/lab-breaking-https-attack)
