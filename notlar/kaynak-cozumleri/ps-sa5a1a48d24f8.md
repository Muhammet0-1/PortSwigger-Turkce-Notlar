---
id: ps-sa5a1a48d24f8
title: WebSocket Kapanması Yeniden Bağlantı ve Güvenilmeyen Başlık Çözümü
tur: kaynak açıklaması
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
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab doğrulanmadı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A20-01](../academy/ps-a20-01.md), [A20-02](../academy/ps-a20-02.md), [B72](../burp/ps-b72.md), [B73](../burp/ps-b73.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab doğrulanmadı  

# WebSocket Kapanması Yeniden Bağlantı ve Güvenilmeyen Başlık Çözümü

## Kaynak çözümü ve uygulama kanıtı

[Resmî lab ve Solution](https://portswigger.net/web-security/websockets/lab-manipulating-handshake-to-exploit-vulnerabilities) okundu. Aşağıdaki akış kaynağın kısa özgün açıklamasıdır; başarılı canlı lab kaydı değildir. [Spoilersız rehbere dön](../lab-rehberleri/ps-la5a1a48d24f8.md).

## Kaynak akışı

Resmî çözüm mesajı Repeater'a taşır. Temel XSS örneği filtrelenir ve bağlantı kapanır; yeniden bağlantı IP yasağı nedeniyle reddedilir. Handshake'e X-Forwarded-For alanı eklenmesi bu labın bağlantı kararını değiştirir. Ardından kaynağın farklı yazımlı HTML olay örneği labdaki kusurlu XSS filtresini geçer. Bunlar aynı hata değildir ve bu görevde uygulanmadı.

## Mekanizma ve güven sınırı

İlk hata, gerçek güvenilir proxy bağlamı kurulmadan istemciden gelen adres bilgisini karar kaynağı saymaktır. İkinci hata, etkin içerik yorumlanacak bağlamı sınırlamak yerine kusurlu imza filtresine güvenmektir. Yeni socket açılması ikinci sorunun çözüldüğünü göstermez. Belirli bir büyük/küçük harf yazımının bu labda kabul edilmesi bütün HTML filtreleri için sonuç değildir.

Özgün veri akışı sorusu: hangi bileşen bir sonraki bileşene taşıdığı değerin güvenilir olduğunu varsaydı? Bağlantı kabulünü içerik doğrulamasıyla, içerik kabulünü diğer aktörün son durumuyla eşitleme. Kaynağın tamamlanma koşulu ile senin kaydettiğin minimum gözlem aynı kapsamda olmayabilir.

## Başarısız sonucu ayır

Önce bağlantı açılamıyor mu, mesaj kabul edilmiyor mu, yoksa alıcıda beklenen etki mi oluşmuyor ayır. Süresi dolmuş oturum ve yanlış bağlantıya gönderim aynı belirtiyi verebilir. Repeater'ın header düzenleme yeteneği, browser JavaScript API'sinin aynı keyfî header'ı gönderebileceğini kanıtlamaz.

Bir console hatası, handshake ret yanıtı ve sessiz bağlantı kapanması aynı olay değildir. Deney günlüğünde önce normal baseline'ı, ardından değişen koşulu ve sonucu belirt. Tek başarılı örnekten bütün runtime veya proxy uygulamaları için evrensel sonuç çıkarma.

## Kök düzeltme ve yeniden test

Forwarded alanlarını yalnız tanımlanmış proxy zincirinde kabul et; edge katmanının dış girdiyi nasıl temizlediği açık olsun. Alıcı metin/HTML bağlamını ayrıca düzelt. Yeniden değerlendirmede normal bağlantı sürerken güvenilmeyen başlık değişikliği ağ kimliğini değiştirmemeli; mesaj içeriğinin alternatif yazımı da etkin içerik üretmemelidir.

## Alıştırmanın açıklamalı cevabı

Hayır. Belirli yeniden bağlantı yolu kapanmış olabilir; mesajın yanlış yorumlayıcıya verilmesi bağımsız kalır. Her sınır için ayrı olumlu/olumsuz kontrol gerekir.

İlgili dersler: [A20-01 - WebSocket Bağlantı Mesaj ve Uygulama Durumunu Ayırmak](../academy/ps-a20-01.md) · [A20-02 - WebSocket Veri Akışında İstemci Sunucu ve İşleme Sınırı](../academy/ps-a20-02.md) · [B72 - WebSocket handshake ile bağlantı ve uygulama kimliğini ayırmak](../burp/ps-b72.md) · [B73 - WebSocket Repeater içinde mesaj yönünü ve durum sırasını korumak](../burp/ps-b73.md)

**Durum:** Kaynak temelli çözüm hazırlandı. Canlı lab, browser WebSocket ve kullanıcı hesap ilerlemesi doğrulanmadı. Cookie, parola veya kişisel sohbet kaydedilmedi. Yerel AP04 DOM deneyi ve A17 CORS deneyi kendi dar kapsamlarında kalır.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/websockets/lab-manipulating-handshake-to-exploit-vulnerabilities)
