---
id: ps-s53ec7cfffd6a
title: Freemarker Nesne Zincirinden Dosya Okuma Yetkisine Çözümü
tur: kaynak açıklaması
seviye: expert
on_kosullar:
- A22-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-in-a-sandboxed-environment
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A22-04](../academy/ps-a22-04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Freemarker Nesne Zincirinden Dosya Okuma Yetkisine Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-in-a-sandboxed-environment) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Product nesnesinden sınıf ve kod kaynağı bilgisine erişim, URI/URL çözümü ve stream okumaya zincirlenir. Direkt komut yetkisi gerekmeksizin dosya okuma oluşur.

## Kamu çözümünün açıklamalı akışı

1. Kaynak çözüm product nesnesini başlangıç alır; Object metodları ve sınıf bilgisi erişimi doğrulanır.
2. Sınıf→protection domain→code source→konum→URI/URL→stream çağrı zincirinde her dönüş tipi ve yetki kaydedilir.
3. Dosya byte’ları sayısal değerler olarak render edilir; bunların metne çevrilmesi görüntüleme katmanıdır, yeni dosya erişimi değildir.
4. Lab çözüm formuna içerik sunulması tamamlanma kapısıdır; bu not hassas dosya içeriğini içermez.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal product render işlev kontrolüdür. Zincirin sınıf erişimi veya stream kenarı kapalıyken hassas çıktı oluşmamalıdır; sandbox yalnız etiketten doğrulanamaz.

## Yanlış pozitif ve alternatif açıklamalar

Sınıf adının görünmesi dosya streamine erişimi kanıtlamaz. Sayısal çıktı ilgisiz bir liste olabilir; zincir ve dosya kaynağı ilişkilendirilmelidir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Template’e dar görünüm nesneleri ver; reflection ve dolaylı resource erişimini sınırla; dosya sistemini süreç yetkileriyle daralt.

## Yeniden test sınırı

Normal render korunurken aynı dış girdinin veri olarak kaldığını ve bu nota özgü hassas nesne/sink yolunun kesildiğini ayrı ölç. Burada gerçek yeniden test yapılmadı.

## Alıştırmanın gerekçeli cevabı

Byte gösteriminin sayısal olması veri ifşasını kaldırmaz; asıl etki okunabilen dosya yetkisidir.

## Tamamlanma ve araç koşulu

Kaynak hedefi sandbox sınırını geçerek belirtilen lab dosyasını okuyup içeriği sunmaktır; dosya okunmadı.

Burp/renderer gözlemleri resmî kaynak yöntemidir; bu üretimde runtime veya hedef işlemi yapılmadı.

İlgili dersler: [A22-04 - Sandbox ve Özel Nesne Zincirlerinde Savunma](../academy/ps-a22-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Resmî lab kartı, varsa Hint/Warning ve Solution gövdesi okundu. Harici exploit veya motor belgesi bu kaynak okumasıyla tamamen incelenmiş sayılmaz. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-in-a-sandboxed-environment)
