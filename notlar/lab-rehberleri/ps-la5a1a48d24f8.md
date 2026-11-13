---
id: ps-la5a1a48d24f8
title: WebSocket Handshake ve Mesaj Filtresi İçin Ayrı Kanıt
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A20-01
- A20-02
- B72
- B73
kaynaklar:
- https://portswigger.net/web-security/websockets/lab-manipulating-handshake-to-exploit-vulnerabilities
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A20-01](../academy/ps-a20-01.md), [A20-02](../academy/ps-a20-02.md), [B72](../burp/ps-b72.md), [B73](../burp/ps-b73.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# WebSocket Handshake ve Mesaj Filtresi İçin Ayrı Kanıt

## Lab kartı ve hedef

**Resmî başlık:** Manipulating the WebSocket handshake to exploit vulnerabilities  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Public lab açıklaması](https://portswigger.net/web-security/websockets/lab-manipulating-handshake-to-exploit-vulnerabilities)

Mesaj filtresinin sonucu ile WebSocket handshake kabul kararının ayrı kanıt düzeyleri olduğunu araştırmak.

Ön koşullar: [A20-01 - WebSocket Bağlantı Mesaj ve Uygulama Durumunu Ayırmak](../academy/ps-a20-01.md) · [A20-02 - WebSocket Veri Akışında İstemci Sunucu ve İşleme Sınırı](../academy/ps-a20-02.md) · [B72 - WebSocket handshake ile bağlantı ve uygulama kimliğini ayırmak](../burp/ps-b72.md) · [B73 - WebSocket Repeater içinde mesaj yönünü ve durum sırasını korumak](../burp/ps-b73.md)

## Çözüme geçmeden cevapla

1. Normal mesaj ve normal handshake için hangi iki baseline kaydı gerekir?
2. Bir mesajın reddedilmesi ile ayrı bir bağlantının kabul kararını nasıl ayırırsın?
3. İstemcinin sunduğu bir handshake alanının güvenilirliğini hangi sınır kanıtlar?

## Kanıt planı

Önce başarılı normal handshake ile sade normal mesajı iki ayrı baseline olarak kaydet. İlk karşılaştırmada yalnız mesaj içeriğini değiştir; ikinci karşılaştırmada yalnız bir handshake alanını değiştir ve bağlantı kimliklerini karıştırma. Kabul veya ret nedenini gözlemlemeden belirli bir filtre, ağ kimliği ya da yeniden deneme mekanizması varsayma.

İnceleme günlüğünde handshake, mesaj yönü, bağlantı kimliği ve son uygulama durumunu ayır. Bir alanı değiştirirken diğerlerini aynı tut; önceki bağlantının verisini yeni bağlantının sonucu gibi sunma. Ret sonucu kadar aynı normal işlemin çalışmaya devam etmesi de karşı kontrol sağlar. Gizli alanlar yerine sentetik işaret ve veri sahibinin rolünü kaydet.

## Artan ipuçları

> **Tip:** İpucu 1
> Başarılı normal bağlantının mesajı ve handshake kaydını ayrı sakla.

> **Tip:** İpucu 2
> Mesaj sonucu ile ayrı handshake denemesinin kabul/ret kararını farklı kayıtlarda tut.

> **Tip:** İpucu 3
> Kaynak Hint bölümündeki forwarded adres alanının güven modelini incele.

## Alıştırma ve çözüm

Handshake tarafındaki tek bir güven varsayımı düzeltildi. Bu, mesaj içeriğinin destek aktörünün tarayıcısında güvenli işlendiğini kanıtlar mı?

Gerekçeni yazdıktan sonra [Ayrı açıklamalı çözüm](../kaynak-cozumleri/ps-sa5a1a48d24f8.md) notuna geç. Mesaj, bağlantı ve browser etkisi arasında eksik halka varsa onu açık bırak.

## Durum

Kamu açıklaması ve Solution metni okundu. Rehber yazıldı; canlı lab çalıştırılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor. Manuel Proxy/Repeater akışı Burp aracına bağlıdır; public çözümde geçen ek özellik/lisansın kullanıcıda bulunduğu varsayılmaz. Kaynak videoları izlenmiş sayılmaz.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/websockets/lab-manipulating-handshake-to-exploit-vulnerabilities)
