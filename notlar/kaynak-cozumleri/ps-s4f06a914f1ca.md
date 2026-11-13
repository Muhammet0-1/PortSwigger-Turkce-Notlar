---
id: ps-s4f06a914f1ca
title: Etiket Filtresinde İzinli Olayın Etkileşimsiz Tetiklenmesi Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A15-02
- A15-05
- PF05
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-most-tags-and-attributes-blocked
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

# Etiket Filtresinde İzinli Olayın Etkileşimsiz Tetiklenmesi Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-most-tags-and-attributes-blocked) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Arama yansıması HTML bağlamındadır fakat çoğu tag ve attribute WAF tarafından reddedilir. Resmî labda `body` ile `onresize` eşleşmesi kabul edilir; çerçeve boyutu değişince olay, ziyaretçinin ayrıca tıklamasına gerek kalmadan oluşabilir. Buradaki sınır WAF kabulü, DOM oluşumu ve gerçek eventtir.

## Kamu çözümünün açıklamalı akışı

1. Resmî Solution tag ve event ailelerini ayrı denemelerle sınıflandırır; yalnız 200 cevabını başarı sayma.
2. İzinli body/resize çiftinin browser DOM'unda gerçekten yerleşip yerleşmediğini inceleme ölçütü koy.
3. Kaynak çözüm bir iframe'in boyut değişimini olay tetikleyicisi yapar; olayın neden otomatik doğduğunu açıkla.
4. PoC'nin `print()` etkisini WAF aşımı ve DOM oluşumundan ayrı son gözlem olarak kaydet.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Engellenen tag negatif WAF kontrolü; kabul edilen ama tetiklenmeyen olay negatif yürütme kontrolüdür. Aynı tagın düz text olarak görünmesi pozitif kontrol olamaz.

**Pozitif kontrol:** Kamu filtre araştırmasında body ve resize olayı kabul edilen çifttir.

**Negatif kontrol:** Sanitize edilmiş aramada event attribute ve otomatik resize etkisi yoktur.

## Yanlış pozitif ve alternatif açıklamalar

200 yanıt veya `onresize` metninin response'da görünmesi, iframe boyutunun değiştiğini ve olayın çalıştığını göstermez.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

HTML yansımasını bağlama göre encode et; WAF denylistine güvenme. Gerekiyorsa güvenilir HTML sanitizer ve event attribute reddi uygula.

## Yeniden test sınırı

İzinli body/resize kombinasyonunda event attribute oluşmamalı; engellenen taglar ve normal arama aynı politika ile davranmalı.

## Alıştırmanın gerekçeli cevabı

Bu laboratuvarın ayırt edici koşulu izinli body/resize kombinasyonunun ziyaretçi tıklaması olmadan olayı üretebilmesidir; filtre kabulü tek başına XSS kanıtı değildir.

## Tamamlanma ve araç koşulu

WAF'ın genel yasaklarına rağmen kabul ettiği tag ve olay çiftini bulup olayın kurban etkileşimi gerektirip gerektirmediğini ayırmak.

Intruder, iframe, kurban veya canlı lab kullanılmadı; akış yalnız kamu çözümünün yorumudur.

İlgili dersler: [A15-02 - Reflected XSS İstek Yanıt ve Bağlam Kontrolü](../academy/ps-a15-02.md) · [A15-05 - XSS HTML Öznitelik JavaScript ve Şablon Bağlamları](../academy/ps-a15-05.md) · [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Solution, tag/event tarama ayrımını ve `print()` için yeniden boyutlanma tetikleyicisini açıklar; bu lab sayfasında ayrı Hint bölümü yoktur. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-html-context-with-most-tags-and-attributes-blocked)
