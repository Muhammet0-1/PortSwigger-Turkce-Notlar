---
id: ps-sec7ffa1c32b5
title: İzinli Hedefte Open Redirect Sonrası Kararı Yenilemek Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A10-02
- A10-04
kaynaklar:
- https://portswigger.net/web-security/ssrf/lab-ssrf-filter-bypass-via-open-redirection
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab/ağ isteği yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A10-02](../academy/ps-a10-02.md), [A10-04](../academy/ps-a10-04.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab/ağ isteği yok  

# İzinli Hedefte Open Redirect Sonrası Kararı Yenilemek Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/ssrf/lab-ssrf-filter-bypass-via-open-redirection) bu açıklamanın kaynağıdır. **PRACTITIONER** seviyesindeki labın HTML açıklaması, varsa Note ve Solution gövdesi okundu; canlı lab başlatılmadı. İngilizce başlık alias olarak korundu. Kaynaktaki kesin adres, kullanıcı, payload ve OAST alanı kasaya alınmadı.

## Mekanizma ve korunacak ilişki

Fetcher ilk URL'yi izinli yerel uygulama olarak doğrular, fakat uygulamadaki open redirect mutlak iç hedef üretir ve istemci bunu izler. Böylece ilk karar sonraki hedefe yanlışlıkla taşınır. Etki için iki kusur birlikte gerekir: saldırgan denetimli redirect ve her hopta yenilenmeyen SSRF hedef politikası.

## Kamu çözümünün açıklamalı akışı

1. Kamu çözümü stok URL'sini doğrudan farklı hosta çevirmeyi dener ve kısıtlamayı baseline olarak görür.

2. Ürün gezintisindeki yol parametresinin Location başlığına taşındığı open redirect davranışı bulunur.

3. Kaynak, izinli uygulamadaki redirect yolunu stok fetcher'ına verip hedefi labın iç yönetim arayüzüne yönlendirir; kesin adres burada tutulmaz.

4. Yönetim arayüzü göründükten sonra atanmış test kullanıcı işlemi redirect zinciri üzerinden uygulanır. Canlı eylem yapılmadı.

Akış kaynak mekanizmasını öğretir; çalıştırılmış bir exploit, scan, callback veya kullanıcı işlemi değildir. Tam payload, hedef aralığı ve otomasyon ayarı kopyalanmaz.

## Pozitif kontrol ret kontrolü ve alternatifler

Doğrudan dış host reddi pozitif savunma sinyali olsa da redirect kontrolünü kanıtlamaz. Redirect kapalı, göreli ve mutlak Location durumları ayrı test edilir. Her hop bağlantıdan önce değerlendirilir; son güvenli gövde ara hedefi meşrulaştırmaz. Normal next-product işlevi ve normal stok isteği düzeltme sonrası çalışmalıdır.

Yalnız farklı status satırını veya OAST callback'i seçmek kanıtı bozar. Normal işlev, yasak hedefin reddi, ret sonrasında worker/sonuç oluşmaması ve labın gerçek tamamlanma koşulu ayrı kaydedilir. Ağ veya parser hatası, hedef yetkisini otomatik kanıtlamaz.

## Düzeltme ve tekrar sınama

İş gereksinimi yoksa fetcher redirect takibini kapat. Gerekliyse her Location hedefini aynı scheme/host/port/adres/işlem politikasıyla yeniden doğrula; credential ve hassas header'ları yeni hedefe taşımama. Open redirect'i ayrıca yalnız güvenilir göreli hedeflerle düzelt. Egress policy iç yönetim ağını fetcher'dan kapatsın.

Düzeltme aynı iş invariantını normal ve ret kontrolleriyle korumalıdır. Her şeyi engellemek işlevsel başarı değildir. Yerel kâğıt modelleri gerçek resolver, proxy, HTTP istemcisi, Burp veya Academy labı sonucuna dönüşmez.

## Alıştırmanın gerekçeli cevabı

Her satırda `hop`, önceki URL, Location, çözümlenmiş hedef, yöntem, header policy, bağlanan adres ve allow/deny nedeni bulunur. İlk hop izinli olsa bile ikinci hop yeni karardır. Ret bağlantıdan önce olmalı; sonuç nesnesi yayımlanmamalı ve önceki güvenli durum korunmalıdır.

## Tamamlanma ve araç koşulu

Kamu labı, stok fetcher'ı yalnız yerel uygulamaya izin verse de aynı uygulamadaki open redirect üzerinden labın iç yönetim hedefine ulaşmayı ve atanmış test kullanıcısını silmeyi öğretir. Kesin iç adres ve işlem yolu kasaya alınmaz.

Kaynak Repeater kullanır; sayfa belirli edition/sürüm belirtmez. Redirect veya iç hedef isteği çalıştırılmadı.

İlgili dersler: [A10-02 - URL Kararını Parser Redirect ve DNS Adımlarına Bağlamak](../academy/ps-a10-02.md) · [A10-04 - SSRF Savunmasını İstek Yaşam Döngüsüne Dağıtmak](../academy/ps-a10-04.md)

## Araç medya ve okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Lab başlatma, login, hedef taraması, iç adres isteği, Collaborator, payload, kullanıcı silme veya DNS/HTTP otomasyonu yapılmadı. Kullanıcının öğrenmesi ve Academy hesabı bilinmiyor. 2 community video keşfedildi ama izlenmedi; promosyon başlığı öğretim kanıtı sayılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/ssrf/lab-ssrf-filter-bypass-via-open-redirection)
