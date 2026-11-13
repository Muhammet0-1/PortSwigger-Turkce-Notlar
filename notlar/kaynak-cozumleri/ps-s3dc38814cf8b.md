---
id: ps-s3dc38814cf8b
title: İstemci Dönüşümü ile WebSocket Mesajının Güven Sınırı Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A20-01
- A20-02
kaynaklar:
- https://portswigger.net/web-security/websockets/lab-manipulating-messages-to-exploit-vulnerabilities
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab doğrulanmadı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A20-01](../academy/ps-a20-01.md), [A20-02](../academy/ps-a20-02.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab doğrulanmadı  

# İstemci Dönüşümü ile WebSocket Mesajının Güven Sınırı Çözümü

## Kaynak çözümü ve uygulama kanıtı

[Resmî lab ve Solution](https://portswigger.net/web-security/websockets/lab-manipulating-messages-to-exploit-vulnerabilities) okundu. Aşağıdaki akış kaynağın kısa özgün açıklamasıdır; başarılı canlı lab kaydı değildir. [Spoilersız rehbere dön](../lab-rehberleri/ps-l3dc38814cf8b.md).

## Kaynak akışı

Resmî çözüm normal Live chat mesajını WebSockets history içinde bulur. Formda `<` yazıldığında istemcinin HTML encoding yaptığını gözler. Proxy'nin mesajı yakaladığı noktada veri değiştirilerek alıcı browser'da bir alert etkisi oluşturulur; labın hedefi destek aktöründeki etkidir. Bu akış burada çalıştırılmadı.

## Mekanizma ve güven sınırı

Kusur yalnız “WebSocket var” değildir. Mesaj başka bir bileşenden geldiğinde formun dönüşümü atlanabilir; receiver değeri etkin HTML bağlamına koyarsa veri/kod sınırı kaybolur. İstemci normal giriş yolu, server kabul yolu ve diğer aktörün gösterimi aynı kontrol değildir. Geçerli JSON, içerdiği string için HTML güvenliği garantisi vermez.

Özgün veri akışı sorusu: hangi bileşen bir sonraki bileşene taşıdığı değerin güvenilir olduğunu varsaydı? Bağlantı kabulünü içerik doğrulamasıyla, içerik kabulünü diğer aktörün son durumuyla eşitleme. Kaynağın tamamlanma koşulu ile senin kaydettiğin minimum gözlem aynı kapsamda olmayabilir.

## Başarısız sonucu ayır

Kendi browser görünümündeki bir etkiyi diğer aktörde gözlenmiş sonuç gibi kaydetme. Mesaj yönü, bağlantı seçimi, birden fazla Live chat sekmesi ve interception durumu farklı sonucu açıklayabilir. Normal veriyle tekrar kontrol etmeden bütün bağlantıların aynı davrandığını varsayma.

Bir console hatası, handshake ret yanıtı ve sessiz bağlantı kapanması aynı olay değildir. Deney günlüğünde önce normal baseline'ı, ardından değişen koşulu ve sonucu belirt. Tek başarılı örnekten bütün runtime veya proxy uygulamaları için evrensel sonuç çıkarma.

## Kök düzeltme ve yeniden test

Mesaj şemasını server tarafında doğrula; metin gereksinimi varsa receiver'da metin API'si kullan. Zengin HTML gerçekten gerekliyse açık biçim sözleşmesi ve uygun temizleme mekanizması seç. Düzeltme sonrasında Unicode normal mesaj korunmalı, HTML gibi görünen işaretler istenmeyen etkin düğüme dönüşmemelidir.

## Alıştırmanın açıklamalı cevabı

Hayır. Form dışından gelen mesaj aynı receiver yoluna ulaşabiliyorsa sorun sürer. Düzeltmenin veri tüketilen bağlamda ve gerekli server sınırında uygulanması gerekir.

İlgili dersler: [A20-01 - WebSocket Bağlantı Mesaj ve Uygulama Durumunu Ayırmak](../academy/ps-a20-01.md) · [A20-02 - WebSocket Veri Akışında İstemci Sunucu ve İşleme Sınırı](../academy/ps-a20-02.md)

**Durum:** Kaynak temelli çözüm hazırlandı. Canlı lab, browser WebSocket ve kullanıcı hesap ilerlemesi doğrulanmadı. Cookie, parola veya kişisel sohbet kaydedilmedi. Yerel AP04 DOM deneyi ve A17 CORS deneyi kendi dar kapsamlarında kalır.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/websockets/lab-manipulating-messages-to-exploit-vulnerabilities)
