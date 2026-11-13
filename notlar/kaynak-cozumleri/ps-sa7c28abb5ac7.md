---
id: ps-sa7c28abb5ac7
title: Django Template Scope İçinde Yapılandırma İfşası Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A22-03
- PF10
kaynaklar:
- https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-with-information-disclosure-via-user-supplied-objects
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A22-03](../academy/ps-a22-03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Django Template Scope İçinde Yapılandırma İfşası Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-with-information-disclosure-via-user-supplied-objects) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Template’e geçirilen settings nesnesi gizli yapılandırmayı erişilebilir yapar. Shell yetkisi olmadan bilgi ifşası oluşabilir; motorun varsayılan kısıtları aşırı yetkili nesne aktarımını telafi etmez.

## Kamu çözümünün açıklamalı akışı

1. Template düzenlemesindeki hata izinden Django olasılığı belirlenir.
2. Kaynak çözüm debug template özelliğiyle görünür scope’u inceler ve settings nesnesinin açıldığını bulur.
3. Hassas yapılandırma özelliğine erişim render sonucuna anahtarı taşır; labın çözüm teslimi ayrı son durumdur. Bu üretimde değer <REDACTED> olarak bile toplanmadı.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal ürün alanı güvenli veri kontrolüdür. Scope’a verilmemiş nesne erişilememelidir; debug çıktısında nesne adı görmek belirli sırrın okunmasını tek başına göstermez.

## Yanlış pozitif ve alternatif açıklamalar

Bir ayar özelliğinin adı secret değerinin ifşa olduğunu kanıtlamaz. Sahte/boş değer veya yanlış environment farklı sonuç olabilir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Settings ve sır taşıyan genel nesneleri scope’dan çıkar; minimal görünüm verisi kullan; ifşa olmuş anahtarı yenile.

## Yeniden test sınırı

Normal render korunurken aynı dış girdinin veri olarak kaldığını ve bu nota özgü hassas nesne/sink yolunun kesildiğini ayrı ölç. Burada gerçek yeniden test yapılmadı.

## Alıştırmanın gerekçeli cevabı

Kod yürütme olmasa da anahtar ifşası ayrı etkidir; tamamlanma yalnız labın doğrulama sonucu ile belirlenir.

## Tamamlanma ve araç koşulu

Kaynak hedefi framework gizli anahtarını alıp lab doğrulamasına sunmaktır; gerçek anahtar okunmadı veya saklanmadı.

Burp/renderer gözlemleri resmî kaynak yöntemidir; bu üretimde runtime veya hedef işlemi yapılmadı.

İlgili dersler: [A22-03 - Template Belgelerinden Scope ve Nesne Yetkisine](../academy/ps-a22-03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Resmî lab kartı, varsa Hint/Warning ve Solution gövdesi okundu. Harici exploit veya motor belgesi bu kaynak okumasıyla tamamen incelenmiş sayılmaz. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-with-information-disclosure-via-user-supplied-objects)
