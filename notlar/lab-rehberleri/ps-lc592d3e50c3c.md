---
id: ps-lc592d3e50c3c
title: Origin Yansıtmasını Browser Okuma Kanıtından Ayırmak
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A17-02
- A17-03
kaynaklar:
- https://portswigger.net/web-security/cors/lab-basic-origin-reflection-attack
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A17-02](../academy/ps-a17-02.md), [A17-03](../academy/ps-a17-03.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Origin Yansıtmasını Browser Okuma Kanıtından Ayırmak

## Lab kartı ve hedef

**Resmî başlık:** CORS vulnerability with basic origin reflection  
**Zorluk:** APPRENTICE  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/cors/lab-basic-origin-reflection-attack)

Keyfî origin yansıması ile credential koşulunda private response okunmasını ayrı doğrulamak. Ön koşul [A17-02 - CORS Yanıt Okuma Cookie ve Preflight Deneyi](../academy/ps-a17-02.md) ve [A17-03 - CORS Origin Politikasında Güven Zinciri ve Düzeltme](../academy/ps-a17-03.md). Kendi tablonu response okuma, credential koşulu ve server iş kararı olarak üçe ayır.

## Çözüme bakmadan cevapla

1. Normal hesap sayfası hangi AJAX kaynağını okuyor?
2. Header yansıması browser body erişimini tek başına kanıtlar mı?
3. Kaynak aktörün oturumu ile response sahibi nasıl ayrılır?

## Deney taslağı

Baseline normal eğitim hesabının akışıdır. Değişen origin ve aynı kalan endpoint, metot ve hesap koşullarını açık yaz. Header gözlemi ile browser'daki body erişimini ayrı kaydet. Gerçek API key, cookie veya parola değerini kalıcı nota koyma; yalnız hangi alanın hangi aktöre ait olduğunu belirt.

İlk hedef mekanizmayı açıklamaktır. Bir 200 response, bir ACAO başlığı veya bir başarılı XSS göstergesi bütün zinciri tek başına kapatmaz. Başarısız gözlemde önce hangi halkanın sınandığını belirle; farklı tekniğe rastgele geçme.

## Artan ipuçları

> **Tip:** İpucu 1
> Önce normal hesap ekranının history kaydını incele.

> **Tip:** İpucu 2
> Origin girişine göre ACAO çıkışının nasıl değiştiğine bak.

> **Tip:** İpucu 3
> Son kontrol HTTP editöründe değil farklı origin'de çalışan browser script'indedir.

## Alıştırma ve ayrı çözüm

Repeater farklı Origin ile 200/body aldı, browser deneyi yok. Hangi kanıt eksik?

Kendi gerekçeni yazdıktan sonra [Açıklamalı çözüm ve alıştırma cevabı](../kaynak-cozumleri/ps-sc592d3e50c3c.md). Burp Community/Professional ile manuel history/Repeater incelemesi mümkündür; Browser sonucu ayrı kanıttır ve Scanner zorunlu değildir.

## Durum

Kamu giriş/çözüm metni okundu; rehber yazıldı. Canlı lab doğrulanmadı. A17-02'deki yerel 12 test bu labın çözülmesi değildir. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor. Bu rehber dış hedefte işlem yapma yetkisi oluşturmaz.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cors/lab-basic-origin-reflection-attack)
