---
id: ps-s5e150f0e6b6f
title: SVG Alt Öğesinde İzinli Olay Yolunun Keşfi Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A15-02
- A15-05
- PF05
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/contexts/lab-some-svg-markup-allowed
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A15-02](../academy/ps-a15-02.md), [A15-05](../academy/ps-a15-05.md), [PF05](../temeller/ps-pf05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# SVG Alt Öğesinde İzinli Olay Yolunun Keşfi Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-some-svg-markup-allowed) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Arama yansımasındaki WAF çoğu tagı ve attribute'u engellerken belirli SVG markupına izin verir. Kaynak çözüm SVG alt öğesinin animasyon başlangıcı olayından yararlanır. HTML ve SVG'nin namespace ve event semantiği farklı olduğundan yalnız tag adını bulmak yeterli değildir.

## Kamu çözümünün açıklamalı akışı

1. Kamu çözümündeki filtre araştırmasını SVG kök kabulü ve alt öğe kabulü olarak ayır.
2. Animasyonla ilişkili alt öğenin event attribute'unun gerçekten DOM'da korunmasını ayrı kapı yap.
3. Resmî çözüm `animateTransform`/`onbegin` yolunda otomatik olay arar; bunu browser sürümüne bağlı bir örnek olarak açıkla.
4. Son browser uyarısını yalnız render/olay zinciri tamamlanınca bekle; lab sonucu genelleştirilmez.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Yalnız SVG kökü kabul edilen ama alt öğesi reddedilen durum negatif kontrol; olay attribute'u atılan durum da negatif yürütme kontrolüdür.

**Pozitif kontrol:** Kamu filtre sonucunda SVG alt öğe ve onbegin olayı kabul edilir.

**Negatif kontrol:** Güvenli renderda SVG event attribute'u DOM'a geçmez.

## Yanlış pozitif ve alternatif açıklamalar

WAF'ın SVG stringini kabul etmesi, browserın SVG animasyon olayını üretip handlerı işlettiği anlamına gelmez.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

HTML/SVG dahil tüm zengin markupı güvenilir sanitizerla izin listesine göre işle; event attribute ve tehlikeli namespace özelliklerini reddet ya da düz metin göster.

## Yeniden test sınırı

SVG kök/alt öğe/animasyon olayını ayrı sınayarak tehlikeli eventin DOM'a geçmediğini, meşru SVG görünümünün kaldığını doğrula.

## Alıştırmanın gerekçeli cevabı

İzinli SVG alt öğe + izinli başlangıç olayı + browser desteği birlikte gerekir; basit HTML tag denylisti bu kombinasyonu açıklamaz.

## Tamamlanma ve araç koşulu

Engelli HTML taglarının yanında izinli SVG alt öğe ve olayın browserda yürütmeye ulaşıp ulaşmadığını ayrıştırmak.

SVG browser denemesi ve canlı arama isteği yapılmadı.

İlgili dersler: [A15-02 - Reflected XSS İstek Yanıt ve Bağlam Kontrolü](../academy/ps-a15-02.md) · [A15-05 - XSS HTML Öznitelik JavaScript ve Şablon Bağlamları](../academy/ps-a15-05.md) · [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Solution, SVG tag ve event keşfi ardından animasyon başlangıç olayını kullanır; bu lab sayfasında ayrı Hint bölümü yoktur. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (4) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-some-svg-markup-allowed)
