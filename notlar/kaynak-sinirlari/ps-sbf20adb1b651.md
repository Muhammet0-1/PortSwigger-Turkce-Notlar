---
id: ps-sbf20adb1b651
title: Hedefli Taramada İstek Seçimi ve Zaman Bütçesi — Kaynak Çözümünün Sınırı
tur: kaynak sınırı
seviye: practitioner
on_kosullar:
- A31-03
- PF10
kaynaklar:
- https://portswigger.net/web-security/essential-skills/using-burp-scanner-during-manual-testing/lab-discovering-vulnerabilities-quickly-with-targeted-scanning
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: adım adım kaynak çözümü yok; yöntem ve sınır açıklandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

> **Eksik kaynak:** Bu kayıt tamamlanmış yazılı çözüm değildir.

**Ön koşullar:** [A31-03](../academy/ps-a31-03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** adım adım kaynak çözümü yok; yöntem ve sınır açıklandı  

# Hedefli Taramada İstek Seçimi ve Zaman Bütçesi — Kaynak Çözümünün Sınırı

## Son kaynak kontrolü

13.11.2026 22:41 (TSİ) — Kaynak, adım adım çözümü bilerek yayımlamayacağını belirtiyor. Kamu sayfası HTTP 200 ile yeniden açıldı. Yeni yazılı çözüm bulunmadı; bu not tamamlanmış çözüm olarak sayılmıyor. Video içeriği bu kontrolde izlenmedi.

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî lab sayfası](https://portswigger.net/web-security/essential-skills/using-burp-scanner-during-manual-testing/lab-discovering-vulnerabilities-quickly-with-targeted-scanning) okundu. Bu sayfa adım adım çözüm sağlamıyor. Bu dosya tamamlanmış çözüm değil, kaynak sınırı ve çalışma yöntemidir.

## Mekanizma ve güven sınırı

Geniş crawl yerine normal gezinmeden seçilen anlamlı isteğin hedefli audit edilmesi araştırma bütçesini daraltır. Kaynak belirli açığın adını ve adım adım çözümünü vermediğinden hangi mekanizmanın bulunduğu bu notta uydurulmaz.

## Kamu çözümünün açıklamalı akışı

Kaynak, bu lab için bilerek adım adım çözüm yayımlamadığını açıkça söylüyor. Sıralanan çalışma yöntemi editoryal öneridir; resmî exploit çözümü değildir.

Aşağıdaki sorular editoryal çalışma planıdır; resmî çözüm adımları veya denenmiş saldırı değildir.

1. Normal işlevlerden dosya/veri tüketen yüzeyleri ve aktörleri listele; bu olası yüzey sıralaması kaynak çözümü değildir.
2. Yalnız seçilen isteğe bağlı hedefli taramanın üreteceği sinyali, istek/parametre sınırıyla birlikte incelemeyi planla.
3. Bulunan sınıfın mekanizmasını ilgili dersle eşleştir ve dosya içeriği iddiasını bağımsız kanıta bağla. Kaynak bu aşamanın ayrıntılarını kasıtlı olarak açık bırakıyor.

## Pozitif ve negatif kontrol

Normal istek baseline olmalıdır. Farklı parametre veya etkisiz girdi aynı sonucu veriyorsa hipotez zayıflar. Dosya okuma iddiası, genel hata veya yansıma ile değil kaynak ve içerik bağıyla değerlendirilir.

## Yanlış pozitif ve alternatif açıklamalar

Scanner önem derecesi, timeout ve HTTP 500 tek başına dosya okuma kanıtı değildir. Zaman sınırı başarısızlığı açık bulunmadığı anlamına gelmez.

## Düzeltme

Belirlenmemiş bir kök neden için özgül yama uydurulmaz. Önce gerçek veri akışı ve sınıf belirlenir; sonra o sınıfa uygun sunucu denetimi ve regresyon tasarlanır.

## Alıştırmanın gerekçeli cevabı

Scanner bir aday üretir; doğru istek/aktör, etkili mekanizma ve resmî dosya son koşulu ayrıca gerekir. Bu labda kaynak adım adım çözüm sunmadığından tamamlanmış kaynak çözümü kaydı yoktur.

## Kaynak okuma sınırı

Kaynak, bu lab için bilerek adım adım çözüm yayımlamadığını açıkça söylüyor. Sıralanan çalışma yöntemi editoryal öneridir; resmî exploit çözümü değildir. Kaynak Burp Scanner ve ilgili Pro özelliklerini kullanır. Scanner, Repeater ve Collaborator çalıştırılmadı; gerçek kullanıcı/oturum bilgisi toplanmadı. Kamu çözümü tamamlanmış sayılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor; canlı lab açılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/essential-skills/using-burp-scanner-during-manual-testing/lab-discovering-vulnerabilities-quickly-with-targeted-scanning)
