---
id: ps-sd9d4373fbc69
title: HTML Attribute İçinde Yansımadan Event Alanına Geçiş Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A15-05
- PF02
- PF05
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A15-05](../academy/ps-a15-05.md), [PF02](../temeller/ps-pf02.md), [PF05](../temeller/ps-pf05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# HTML Attribute İçinde Yansımadan Event Alanına Geçiş Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Arama girdisi tırnaklı HTML attribute değerine yansır. `<`/`>` kodlanması yeni tagı engeller fakat quote sınırı korunmuyorsa aynı elemente event attribute eklenebilir. Eventin çalışması gerçek kullanıcı etkileşimine bağlıdır.

## Kamu çözümünün açıklamalı akışı

1. Arama isteğinde benzersiz marker kullanıp yansımanın tırnaklı nitelik içinde olduğunu saptama ölçütü koy.
2. Quote ve açılı ayraçların farklı kodlandığını response source üzerinden ayır.
3. Resmî çözüm yeni attribute oluşturarak hover olayında `alert` PoC'si arar; event tetikleyicisini payload metninden ayrı kaydet.
4. Kurban tarayıcısının olayı üretip üretmediğini uygulama kanıtı olmadan varsayma.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Quote da encode edilen çıktı negatif kontrol; yalnız HTML text düğümüne yansıtma başka bağlamdır. Olay üretmeyen browserda attribute varlığı etki değildir.

**Pozitif kontrol:** Kaynak labda marker tırnaklı HTML attribute değerinde görünür.

**Negatif kontrol:** Quote korununca yeni onmouseover türü attribute oluşmaz.

## Yanlış pozitif ve alternatif açıklamalar

Kendi browserında mouse hareketiyle çıkan uyarı, simüle kurbanın aynı olayı yapacağını göstermez.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Nitelik değerini DOM property API ile güvenli atayıp URL/event attribute politikasını uygula; HTML şablonunda quote dahil bağlama uygun encode et.

## Yeniden test sınırı

Quote/angle karakterleriyle oluşan DOM'da yeni event attribute bulunmamalı; normal arama alanı değeri korunmalı.

## Alıştırmanın gerekçeli cevabı

HTML metinindeki `<`/`>` koruması attribute quote sınırını korumaz. Olay gerçekleşmeden `onmouseover` benzeri attribute yalnız riskli DOM durumudur.

## Tamamlanma ve araç koşulu

Açılı ayraçlar kodlandığında da tırnaklı nitelik sınırının ayrı bir güvenlik sınırı olduğunu görmek.

Bu taslak arama isteği veya kurban hover olayı üretmedi.

İlgili dersler: [A15-05 - XSS HTML Öznitelik JavaScript ve Şablon Bağlamları](../academy/ps-a15-05.md) · [PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md) · [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Hint kurban etkileşimi farkını, Solution attribute bağlamını açıklar. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded)
