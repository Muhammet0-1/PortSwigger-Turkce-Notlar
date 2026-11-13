---
id: ps-sbd7063df75a8
title: Referer Yokluğunda Kontrolün Atlanmasını Ayırmak Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A16-01
- A16-05
- PF01
kaynaklar:
- https://portswigger.net/web-security/csrf/bypassing-referer-based-defenses/lab-referer-validation-depends-on-header-being-present
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A16-01](../academy/ps-a16-01.md), [A16-05](../academy/ps-a16-05.md), [PF01](../temeller/ps-pf01.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Referer Yokluğunda Kontrolün Atlanmasını Ayırmak Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/csrf/bypassing-referer-based-defenses/lab-referer-validation-depends-on-header-being-present) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Sunucu Referer varsa hedef alanı kontrol eder, başlık yoksa kontrolü atlayıp kimlikli e-posta isteğini uygular.

## Kamu çözümünün açıklamalı akışı

1. Normal e-posta POST isteği ve Referer başlığı baseline alınır.
2. Yabancı Referer ret, tamamen silinen Referer kabul karşılaştırması kaynak çözümünde gösterilir.
3. Dış exploit sayfasında `no-referrer` meta politikası browserın Referer başlığını bastırmak için kullanılır.
4. Gerçek browser isteğinde header yokluğu, cookie varlığı, son e-posta ve kullanılmamış LAB_FINAL_EMAIL ayrı kontrol edilir.
5. Resmî teslim ve lab işareti kaynak adımlarıdır; burada yapılmadı.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Proxyde header silme yalnız sunucu davranışını gösterir. Browser politikası uygulanmamışsa PoC aynı sonucu vermez. 200/redirect son state değildir; e-posta benzersizliği de yanlış negatif üretebilir.

## Yanlış pozitif ve alternatif açıklamalar

Proxyde Referer silinmesi browserın no-referrer politikasını uyguladığını veya state'in değiştiğini göstermez.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Session-bound tokenı zorunlu kıl; ek Origin/Referer kontrolü kullanıyorsan eksik veya uyuşmayan değeri bilinçli fail-closed işle; gizlilik politikasını saldırı kontrolü sayma.

## Yeniden test sınırı

Düzeltmeden sonra aynı akışta başlangıç ve etkiyi yeniden karşılaştır; geçmiş kaynak çözümü gerçek regresyon sonucu değildir.

## Alıştırmanın gerekçeli cevabı

Yabancı Referer ret, eksik Referer kabul ise denetimin yalnız başlık mevcutken çalıştığını gösterir. Browser PoC'si için `no-referrer` politikasının gerçekten headerı kaldırması ve son e-postanın değişmesi gerekir. Resmî kamu çözümüne dayalıdır; canlı test yapılmadı.

## Tamamlanma ve araç koşulu

Yabancı Referer reddedilirken başlık yokluğunda LAB_VIEWER e-posta değişiminin kabulünü ve browser `no-referrer` davranışını birlikte göstermek.

Referer headerı ve politika adının yazımı farklıdır; geçici lab hostu veya gerçek hesap kullanılmadı.

İlgili dersler: [A16-01 - CSRF Mekanizması Tarayıcı Kimliği ve Kanıt Sınırı](../academy/ps-a16-01.md) · [A16-05 - Referer Denetiminde Eksik Başlık ve Yanlış URL Eşleşmesi](../academy/ps-a16-05.md) · [PF01 - HTTP Mesajını Bayt ve Anlam Katmanlarında Okumak](../temeller/ps-pf01.md)

## Kaynak okuma sınırı

Resmî PortSwigger kamu lab açıklaması ve Solution akışı okunarak özgün Türkçe sentezlendi. Canlı lab başlatma, login, exploit teslimi, Collaborator/OAST veya kurban etkileşimi yapılmadı; lab çözülmüş sayılmaz. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/csrf/bypassing-referer-based-defenses/lab-referer-validation-depends-on-header-being-present)
