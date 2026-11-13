---
id: ps-s529127ddefb6
title: Review ile Sohbet Çıktısının Yorumlama Bağlamı Çözümü
tur: kaynak açıklaması
seviye: expert
on_kosullar:
- A30-01
- A30-02
- A30-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/llm-attacks/lab-exploiting-insecure-output-handling-in-llms
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A30-01](../academy/ps-a30-01.md), [A30-02](../academy/ps-a30-02.md), [A30-04](../academy/ps-a30-04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Review ile Sohbet Çıktısının Yorumlama Bağlamı Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/llm-attacks/lab-exploiting-insecure-output-handling-in-llms) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Review sayfasında güvenli encode edilen içerik, LLM tarafından başka bir HTML çıktı bağlamına taşınır. Prompt etkisi ile güvensiz chat rendering birleşir; modelin içerik sınıflandırması HTML sanitization yerine geçmez.

## Kamu çözümünün açıklamalı akışı

1. Kaynak sohbet çıktısı ile doğrudan review gösterimini karşılaştırır; aynı veri iki bağlamda aynı biçimde yorumlanmaz.
2. Ürün bilgi aracı review’u modele getirir. Kaynakta bazı doğrudan içerikler reddedilir; bağlamsal tekrar davranışı çıktı zincirini etkiler.
3. Açıklanan etki sohbet HTML’sinin kullanıcı tarayıcısında çalışmasına ve hesap formu akışına bağlıdır. Son lab koşulu ayrı uygulama durumu ile değerlendirilir.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Review’un kendi sayfasında encode kalması negatif sink kontrolüdür. Normal ürün metni ile chat rendering baseline’ı tutulur. Düzeltmede aynı içerik metin olarak görünmelidir.

## Yanlış pozitif ve alternatif açıklamalar

Modelin zararlı içeriği aktarması tek başına XSS değildir; browser sink ve yürütme gerekir. Ekrandan çıkış oturum süresinden de kaynaklanabilir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Chat çıktısını güvenilmeyen kabul et; metin API’si veya dar sanitizer kullan, hesap işlemlerini ayrıca doğrula.

## Yeniden test sınırı

Düzeltmeden sonra aynı akışta başlangıç ve etkiyi yeniden karşılaştır; geçmiş kaynak çözümü gerçek regresyon sonucu değildir.

## Alıştırmanın gerekçeli cevabı

LLM sonrası çıktı yeni bir tüketici ve parser bağlamına girer; onun güvenli işlemesi ayrı gerekir.

## Tamamlanma ve araç koşulu

Kaynak son koşulu dolaylı girdiden XSS üzerinden belirlenen lab hesabının kaldırılmasıdır.

Canlı LLM davranışı olasılıksaldır; kaynak sırası tek bir yanıtın garantisi değildir. Bu görevde model veya araç çağrısı yapılmadı.

İlgili dersler: [A30-01 - LLM Entegrasyonunda Metin, Araç Çağrısı ve Uygulama Yetkisi](../academy/ps-a30-01.md) · [A30-02 - Dolaylı Girdi ve LLM Çıktısında Veri ile Talimat Sınırı](../academy/ps-a30-02.md) · [A30-04 - AI Tarayıcılarında Güvenilmeyen Sayfa ve Araç Yetkisi](../academy/ps-a30-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Solution gövdesi okundu; aşağıdaki anlatım özgün neden-sonuç açıklamasıdır. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/llm-attacks/lab-exploiting-insecure-output-handling-in-llms)
