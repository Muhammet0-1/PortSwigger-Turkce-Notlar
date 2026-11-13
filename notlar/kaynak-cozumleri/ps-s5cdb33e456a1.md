---
id: ps-s5cdb33e456a1
title: Tornado İfade Bağlamı ve Gecikmiş Render Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A22-02
- PF10
kaynaklar:
- https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-basic-code-context
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A22-02](../academy/ps-a22-02.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Tornado İfade Bağlamı ve Gecikmiş Render Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-basic-code-context) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Tercih edilen ad alanı string değil template içindeki property ifadesi olarak kullanılır. Ayarı kaydetme ile yorum sayfasını yeniden render etme farklı isteklerdir.

## Kamu çözümünün açıklamalı akışı

1. Normal ad seçeneklerinin kullanıcı nesnesi propertylerine karşılık geldiğini ve yorum sayfasında kullanıldığını belirle.
2. Kaynak çözüm mevcut ifade bağlamını kapatıp yeni zararsız ifade ekleyerek context sınırını doğrular.
3. Tornado statement ve expression sözdizimiyle host Python yetkisine geçiş açıklanır; yorum sayfasının yeniden yüklenmesi renderı tetikler.
4. Resmî dosya son durumu nihai etkidir; ayar endpointinin 200 dönmesi tek başına tamamlanma değildir.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Geçerli property normal adı verir; olmayan property/hatalı ifade farklı hata kontrolüdür. Ayar kaydedilip render sayfası açılmadığında aynı yan etkinin oluşmaması tetikleyici bağı gösterir.

## Yanlış pozitif ve alternatif açıklamalar

Kalıcı ad değişikliği ve template yürütme aynı değildir. Farklı yorum veya cache eski sonucu gösterebilir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Ad seçimini sabit enum→property eşlemesine sınırla; template ifadesinin kaynağını kullanıcıya bırakma.

## Yeniden test sınırı

Normal render korunurken aynı dış girdinin veri olarak kaldığını ve bu nota özgü hassas nesne/sink yolunun kesildiğini ayrı ölç. Burada gerçek yeniden test yapılmadı.

## Alıştırmanın gerekçeli cevabı

Kayıt isteği state değiştirir, yorum sayfası render eder; iki aşamanın kanıtı ayrı tutulmalıdır.

## Tamamlanma ve araç koşulu

Resmî kartın hedefi Tornado belgelerini kullanarak kod yürütme yolunu belirlemek ve belirtilen eğitim dosyasını silmektir. Runtime veya dosya işlemi yapılmadı.

Burp/renderer gözlemleri resmî kaynak yöntemidir; bu üretimde runtime veya hedef işlemi yapılmadı.

İlgili dersler: [A22-02 - SSTI Tespitinde Bağlam Motor ve Karşıörnek](../academy/ps-a22-02.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Resmî lab kartı, varsa Hint/Warning ve Solution gövdesi okundu. Harici exploit veya motor belgesi bu kaynak okumasıyla tamamen incelenmiş sayılmaz. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-basic-code-context)
