---
id: ps-l3dc38814cf8b
title: WebSocket Mesajında Destek Aktörü Etki Kanıtı
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A20-01
- A20-02
kaynaklar:
- https://portswigger.net/web-security/websockets/lab-manipulating-messages-to-exploit-vulnerabilities
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A20-01](../academy/ps-a20-01.md), [A20-02](../academy/ps-a20-02.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# WebSocket Mesajında Destek Aktörü Etki Kanıtı

## Lab kartı ve hedef

**Resmî başlık:** Manipulating WebSocket messages to exploit vulnerabilities  
**Zorluk:** APPRENTICE  
**Kaynak:** [Public lab açıklaması](https://portswigger.net/web-security/websockets/lab-manipulating-messages-to-exploit-vulnerabilities)

Bir WebSocket mesajının gönderilmesi ile destek aktörünün tarayıcısındaki gözlenebilir etkinin hangi kanıt halkalarıyla bağlandığını araştırmak.

Ön koşullar: [A20-01 - WebSocket Bağlantı Mesaj ve Uygulama Durumunu Ayırmak](../academy/ps-a20-01.md) · [A20-02 - WebSocket Veri Akışında İstemci Sunucu ve İşleme Sınırı](../academy/ps-a20-02.md)

## Çözüme geçmeden cevapla

1. Normal live chat mesajı tarayıcıdan destek aktörüne giderken hangi katmanlardan geçiyor?
2. Gönderdiğin değer ile WebSocket history'de gözlenen değer aynı mı?
3. Kendi tarayıcındaki gözlemi destek aktörünün tarayıcı etkisinden hangi kanıt ayırır?

## Kanıt planı

İlk karşılaştırmada sade ve sentetik bir işaretin gönderici arayüzü, WebSocket history kaydı ve normal alıcı görünümündeki temsillerini ayrı satırlara yaz. Sonraki karşılaştırmada yalnız mesaj değerini değiştir; bağlantı kimliği, yön ve aktörler aynı kalsın. Bir değerin görünmesi, diğer aktörün tarayıcısında güvenlik etkisi oluştuğunu tek başına kanıtlamaz.

İnceleme günlüğünde handshake, mesaj yönü, bağlantı kimliği ve son uygulama durumunu ayır. Bir alanı değiştirirken diğerlerini aynı tut; önceki bağlantının verisini yeni bağlantının sonucu gibi sunma. Ret sonucu kadar aynı normal işlemin çalışmaya devam etmesi de karşı kontrol sağlar. Gizli alanlar yerine sentetik işaret ve veri sahibinin rolünü kaydet.

## Artan ipuçları

> **Tip:** İpucu 1
> Live chat normal akışını ve mesaj yönünü kaydet.

> **Tip:** İpucu 2
> Gönderdiğin değer ile WebSocket history'de kaydedilen değeri karşılaştır.

> **Tip:** İpucu 3
> Kendi tarayıcı görünümünü destek aktörünün gözlenebilir etkisinden ayrı kanıtla.

## Alıştırma ve çözüm

Gönderici arayüzünde bir güvenlik kontrolü gözledin. Bu tek başına server ve destek aktöründeki işleme yolunun kapandığını kanıtlar mı?

Gerekçeni yazdıktan sonra [Ayrı açıklamalı çözüm](../kaynak-cozumleri/ps-s3dc38814cf8b.md) notuna geç. Mesaj, bağlantı ve browser etkisi arasında eksik halka varsa onu açık bırak.

## Durum

Kamu açıklaması ve Solution metni okundu. Rehber yazıldı; canlı lab çalıştırılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor. Manuel Proxy/Repeater akışı Burp aracına bağlıdır; public çözümde geçen ek özellik/lisansın kullanıcıda bulunduğu varsayılmaz. Kaynak videoları izlenmiş sayılmaz.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/websockets/lab-manipulating-messages-to-exploit-vulnerabilities)
