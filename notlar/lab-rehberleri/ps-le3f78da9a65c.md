---
id: ps-le3f78da9a65c
title: Diagnostic Bilginin Proxy Güvenini Açığa Çıkarması
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A07-04
- B06
kaynaklar:
- https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-authentication-bypass
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı; canlı lab doğrulanmadı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A07-04](../academy/ps-a07-04.md), [B06](../burp/ps-b06.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı; canlı lab doğrulanmadı  

# Diagnostic Bilginin Proxy Güvenini Açığa Çıkarması

## Lab kimliği ve durum

**Özgün başlık:** Authentication bypass via information disclosure. **Seviye:** APPRENTICE (30 Ekim 2026 resmî anonim lab kataloğu). [Kamuya açık giriş](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-authentication-bypass). Bu sayfa spoilersız öğrenme rehberidir; çözüm ayrı dosyadadır.

Kaynak açıklaması ve çözüm okundu; canlı instance açılmadı. Kullanıcının öğrenme/Academy hesabı durumu **bilinmiyor**. Kaynaktaki hedefin anlatılması, burada gerçekleştiği anlamına gelmez.

## Öğrenme amacı ve ön bilgiler

Tanılama bilgisinin gizli bir başlık adını göstermesi ile uygulamanın o beyana yanlış güvenmesini ayrı açıklamak.

Ön ders: [A07-04 - Hesap Verisi ve Proxy Başlıklarında Bilginin Yetkiye Dönüşmesi](../academy/ps-a07-04.md). HTTP/kimlik/kanıt için PF01, PF03 ve PF10. Manuel browser, Proxy history ve Repeater yeterli başlangıç araçlarıdır; Scanner zorunlu değildir. Community/Professional ayrımı B01/B06'da; otomatik engagement araçları mevcut değilse ilgili ham yanıt elle okunabilir.

## Keşif soruları

1. Yönetim yolundaki ret mesajı hangi güven varsayımını açığa çıkarıyor?
2. Bir ara katmanın eklediği alanı istemcinin de gönderebilmesi neyi değiştirir?
3. Başlık adının gizlenmesi neden doğru authorization tasarımı değildir?

## Artan ipuçları

> **Hint:** İpucu 1
> Önce yönetim yolunun normal ret koşulunu oku.

> **Hint:** İpucu 2
> Diagnostic davranış, origin'e ulaşan isteğin ara katmanda değişen biçimini gösterebilir.

> **Hint:** İpucu 3
> İç beyanı dış istemci sağlayabiliyorsa bu beyanın kaynağına ilişkin varsayım kırılır.

## Kanıtı kaydetmeden önce

Hangi isteği hangi aktörle gönderdiğini, normal beklentiyi ve gözlemin anlamını ayır. Geçici lab host'u ve secret değerleri kalıcı nota kopyalama. Buradaki rehber doğrudan PortSwigger dokümantasyon sunucusunu test hedefi yapmaz; uygulama ancak sana tahsisli ayrı labda çalışılabilir.

## Kısa aktarım alıştırması

Başlığın adını X-Internal-2 yapmak ve TRACE'i kapatmak yeterli mi?

Cevabı ve kaynak çözümünü görmek için [ayrı çözüm notunu](../kaynak-cozumleri/ps-se3f78da9a65c.md) aç. Önce kendi hipotezini yaz; yanıtı okuman labı solved veya bağımsız çözülmüş yapmaz.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-authentication-bypass)
