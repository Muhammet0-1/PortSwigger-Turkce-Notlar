---
id: ps-l7970b94eec3b
title: Yedek Dosyanın Kaynak Metnini Açığa Çıkarması
tur: lab rehberi
seviye: apprentice
on_kosullar:
- A07-03
- B06
kaynaklar:
- https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-via-backup-files
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı; canlı lab doğrulanmadı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A07-03](../academy/ps-a07-03.md), [B06](../burp/ps-b06.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı; canlı lab doğrulanmadı  

# Yedek Dosyanın Kaynak Metnini Açığa Çıkarması

## Lab kimliği ve durum

**Özgün başlık:** Source code disclosure via backup files. **Seviye:** APPRENTICE (30 Ekim 2026 resmî anonim lab kataloğu). [Kamuya açık giriş](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-via-backup-files). Bu sayfa spoilersız öğrenme rehberidir; çözüm ayrı dosyadadır.

Kaynak açıklaması ve çözüm okundu; canlı instance açılmadı. Kullanıcının öğrenme/Academy hesabı durumu **bilinmiyor**. Kaynaktaki hedefin anlatılması, burada gerçekleştiği anlamına gelmez.

## Öğrenme amacı ve ön bilgiler

Yol ipucu, dizin listesi ve kaynak dosyasının ham içeriğini birbirinden ayırarak yanlış yayın paketini teşhis etmek.

Ön ders: [A07-03 - Yayın Paketinde Yedek Dosya ve Git Geçmişi](../academy/ps-a07-03.md). HTTP/kimlik/kanıt için PF01, PF03 ve PF10. Manuel browser, Proxy history ve Repeater yeterli başlangıç araçlarıdır; Scanner zorunlu değildir. Community/Professional ayrımı B01/B06'da; otomatik engagement araçları mevcut değilse ilgili ham yanıt elle okunabilir.

## Keşif soruları

1. Crawler yönergesi kimlere erişim izni verir?
2. Bir .bak dosyasının yorumlanması kaynak dosyayla aynı olmak zorunda mı?
3. Kaynakta sabit bir veri görünmesi onun çalışan serviste geçerliliğini kanıtlar mı?

## Artan ipuçları

> **Hint:** İpucu 1
> Public crawler dosyaları bazen yayın yapısına ilişkin ad verir.

> **Hint:** İpucu 2
> Yolun bulunması, içeriğinin okunmasıyla aynı aşama değildir.

> **Hint:** İpucu 3
> Yedek kopyadaki bağlantı yapılandırması labın istediği bilgiyi açıklayabilir.

## Kanıtı kaydetmeden önce

Hangi isteği hangi aktörle gönderdiğini, normal beklentiyi ve gözlemin anlamını ayır. Geçici lab host'u ve secret değerleri kalıcı nota kopyalama. Buradaki rehber doğrudan PortSwigger dokümantasyon sunucusunu test hedefi yapmaz; uygulama ancak sana tahsisli ayrı labda çalışılabilir.

## Kısa aktarım alıştırması

Dizin listesi kapatıldı fakat bilinen yedek URL'si hâlâ kaynak metni veriyor. Bulguyu kapatır mısın?

Cevabı ve kaynak çözümünü görmek için [ayrı çözüm notunu](../kaynak-cozumleri/ps-s7970b94eec3b.md) aç. Önce kendi hipotezini yaz; yanıtı okuman labı solved veya bağımsız çözülmüş yapmaz.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-via-backup-files)
