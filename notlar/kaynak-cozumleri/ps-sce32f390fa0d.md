---
id: ps-sce32f390fa0d
title: Freemarker Nesne Oluşturma Yetkisini Belgelerle İzlemek Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A22-03
- PF10
kaynaklar:
- https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-using-documentation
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

# Freemarker Nesne Oluşturma Yetkisini Belgelerle İzlemek Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-using-documentation) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

İçerik yöneticisi template düzenleyebilir; Freemarker new built-in’i TemplateModel uygulayan Java sınıflarına erişim verir. Kaynak Execute sınıfına geçişin sonucunu açıklar.

## Kamu çözümünün açıklamalı akışı

1. Geçersiz değişken denemesiyle oluşan hata izinden Freemarker motorunu belirle; bunun yalnız motor kanıtı olduğunu kaydet.
2. Kaynak çözüm güvenlik FAQ’sından new built-in riskini, built-in başvurusundan sınıf koşulunu, JavaDoc’tan Execute yetkisini izler.
3. Geçersiz syntax kaldırılıp ilgili yeteneğin kullanıldığı template kaydedilir; ürün sayfası render edilince resmî dosya etkisi oluşur.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal ürün template’i normal çıktı üretir. Tanımsız isim hatası motoru gösterir, kod yürütmeyi göstermez; sınıf oluşturma kısıtı olan ortam bu yolu reddetmelidir.

## Yanlış pozitif ve alternatif açıklamalar

Freemarker adı aynı olsa bile resolver ve new kısıtları değişebilir. Template editörü rolü OS yetkisi anlamına gelmez.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Kullanıcı template düzenlemesini dar yetkili dilde tut; sınıf oluşturma resolverını ve görünür nesneleri sınırla; süreç yetkisini azalt.

## Yeniden test sınırı

Normal render korunurken aynı dış girdinin veri olarak kaldığını ve bu nota özgü hassas nesne/sink yolunun kesildiğini ayrı ölç. Burada gerçek yeniden test yapılmadı.

## Alıştırmanın gerekçeli cevabı

Motorun belgelenmiş sınıf koşulu ve uygulamanın gerçek resolverı doğrulanmadan eski bir örneğin her ortamda işleyeceği söylenemez.

## Tamamlanma ve araç koşulu

Resmî kartın hedefi template motorunu tanımlamak, belgelerinden kod yürütme yolunu belirlemek ve belirtilen eğitim dosyasını silmektir. Template veya dosya işlemi yapılmadı.

Burp/renderer gözlemleri resmî kaynak yöntemidir; bu üretimde runtime veya hedef işlemi yapılmadı.

İlgili dersler: [A22-03 - Template Belgelerinden Scope ve Nesne Yetkisine](../academy/ps-a22-03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Resmî lab kartı, varsa Hint/Warning ve Solution gövdesi okundu. Harici exploit veya motor belgesi bu kaynak okumasıyla tamamen incelenmiş sayılmaz. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-using-documentation)
