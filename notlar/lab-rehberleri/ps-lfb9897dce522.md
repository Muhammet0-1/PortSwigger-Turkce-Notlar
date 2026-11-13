---
id: ps-lfb9897dce522
title: Null Origin Güvenini Opaque Belge Bağlamında İncelemek
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A17-02
- A17-03
kaynaklar:
- https://portswigger.net/web-security/cors/lab-null-origin-whitelisted-attack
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

# Null Origin Güvenini Opaque Belge Bağlamında İncelemek

## Lab kartı ve hedef

**Resmî başlık:** CORS vulnerability with trusted null origin  
**Zorluk:** APPRENTICE  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/cors/lab-null-origin-whitelisted-attack)

Null origin metnini belirli bir güvenilir uygulama kimliği sanmanın neden yanlış olduğunu açıklamak. Ön koşul [A17-02 - CORS Yanıt Okuma Cookie ve Preflight Deneyi](../academy/ps-a17-02.md) ve [A17-03 - CORS Origin Politikasında Güven Zinciri ve Düzeltme](../academy/ps-a17-03.md). Kendi tablonu response okuma, credential koşulu ve server iş kararı olarak üçe ayır.

## Çözüme bakmadan cevapla

1. Null bir hostname mi, origin serialization sonucu mu?
2. Hangi frame yeteneği script'i açar, hangisi origin kısıtını kaldırır?
3. API body'si okunmazsa hangi cookie ve response koşulları ayrı kontrol edilir?

## Deney taslağı

Baseline normal eğitim hesabının akışıdır. Değişen origin ve aynı kalan endpoint, metot ve hesap koşullarını açık yaz. Header gözlemi ile browser'daki body erişimini ayrı kaydet. Gerçek API key, cookie veya parola değerini kalıcı nota koyma; yalnız hangi alanın hangi aktöre ait olduğunu belirt.

İlk hedef mekanizmayı açıklamaktır. Bir 200 response, bir ACAO başlığı veya bir başarılı XSS göstergesi bütün zinciri tek başına kapatmaz. Başarısız gözlemde önce hangi halkanın sınandığını belirle; farklı tekniğe rastgele geçme.

## Artan ipuçları

> **Tip:** İpucu 1
> Normal hesap AJAX akışını ve response paylaşım başlıklarını ayır.

> **Tip:** İpucu 2
> Origin değerinin özel bir opaque bağlamda nasıl oluştuğunu düşün.

> **Tip:** İpucu 3
> Script çalışabilen fakat normal origin yeteneği açılmayan frame koşulunu incele.

## Alıştırma ve ayrı çözüm

İki ayrı sandboxed belgenin Origin metni null. Aynı güvenilir uygulama mı?

Kendi gerekçeni yazdıktan sonra [Açıklamalı çözüm ve alıştırma cevabı](../kaynak-cozumleri/ps-sfb9897dce522.md). Burp Community/Professional ile manuel history/Repeater incelemesi mümkündür; Browser sonucu ayrı kanıttır ve Scanner zorunlu değildir.

## Durum

Kamu giriş/çözüm metni okundu; rehber yazıldı. Canlı lab doğrulanmadı. A17-02'deki yerel 12 test bu labın çözülmesi değildir. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor. Bu rehber dış hedefte işlem yapma yetkisi oluşturmaz.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cors/lab-null-origin-whitelisted-attack)
