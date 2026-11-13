---
id: ps-l24a08efcf7b2
title: Cross Site WebSocket Bağlantısında Geçmiş Mesaj ve Aktör Kanıtı
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A20-01
- A20-03
- B72
kaynaklar:
- https://portswigger.net/web-security/websockets/cross-site-websocket-hijacking/lab
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A20-01](../academy/ps-a20-01.md), [A20-03](../academy/ps-a20-03.md), [B72](../burp/ps-b72.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Cross Site WebSocket Bağlantısında Geçmiş Mesaj ve Aktör Kanıtı

## Lab kartı ve hedef

**Resmî başlık:** Cross-site WebSocket hijacking  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Public lab açıklaması](https://portswigger.net/web-security/websockets/cross-site-websocket-hijacking/lab)

Browser origin, uygun oturum, bağlantı kabulü ve uygulama mesaj etkisini birlikte değerlendirmek.

Ön koşullar: [A20-01 - WebSocket Bağlantı Mesaj ve Uygulama Durumunu Ayırmak](../academy/ps-a20-01.md) · [A20-03 - Cross Site WebSocket Hijacking İçin Origin ve Oturum Modeli](../academy/ps-a20-03.md) · [B72 - WebSocket handshake ile bağlantı ve uygulama kimliğini ayırmak](../burp/ps-b72.md)

## Çözüme geçmeden cevapla

1. Normal yeniden yüklemede geçmiş mesajların hangi olaydan sonra döndüğünü nasıl belirlersin?
2. Handshake kabulü dışında hangi browser ve cookie koşulu gerekiyor?
3. Kendi geçmişin ile eğitim aktörünün geçmişini hangi kanıt ayırır?

## Kanıt planı

Normal hesap akışında geçmişin dönüş zamanını, yönünü ve bağlantı kimliğini baseline olarak kaydet; bunu hangi uygulama mesajının tetiklediğini çözüm açılana kadar hipotez olarak tut. Başka origin bağlamında dönen verinin hangi aktöre ait olduğu ayrıca kanıtlanmalıdır. Bir dış etkileşim veya HTTP durum kodu tek başına bütün zinciri doğrulamaz.

İnceleme günlüğünde handshake, mesaj yönü, bağlantı kimliği ve son uygulama durumunu ayır. Bir alanı değiştirirken diğerlerini aynı tut; önceki bağlantının verisini yeni bağlantının sonucu gibi sunma. Ret sonucu kadar aynı normal işlemin çalışmaya devam etmesi de karşı kontrol sağlar. Gizli alanlar yerine sentetik işaret ve veri sahibinin rolünü kaydet.

## Artan ipuçları

> **Tip:** İpucu 1
> Normal chat akışını yeniden yükleme öncesi/sonrası karşılaştır.

> **Tip:** İpucu 2
> Geçmişi isteyen mesaj ile bağlantıyı kuran HTTP isteği farklı kayıtlardır.

> **Tip:** İpucu 3
> Kendi oturumundaki veriyi tahsisli eğitim aktörüne atfedilen veriden ayrı kanıtla.

## Alıştırma ve çözüm

Repeater'da farklı Origin ile bağlantı açıldı fakat browser deneyi yapılmadı. CSWSH kanıtı tamam mı?

Gerekçeni yazdıktan sonra [Ayrı açıklamalı çözüm](../kaynak-cozumleri/ps-s24a08efcf7b2.md) notuna geç. Mesaj, bağlantı ve browser etkisi arasında eksik halka varsa onu açık bırak.

## Durum

Kamu açıklaması ve Solution metni okundu. Rehber yazıldı; canlı lab çalıştırılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor. Manuel Proxy/Repeater akışı Burp aracına bağlıdır; public çözümde geçen ek özellik/lisansın kullanıcıda bulunduğu varsayılmaz. Kaynak videoları izlenmiş sayılmaz.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/websockets/cross-site-websocket-hijacking/lab)
