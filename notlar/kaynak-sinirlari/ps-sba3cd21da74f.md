---
id: ps-sba3cd21da74f
title: AI Tarayıcısı Savunmaları ve Veri Görünürlüğü — Kaynak Çözümünün Sınırı
tur: kaynak sınırı
seviye: practitioner
on_kosullar:
- A30-01
- A30-02
- A30-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/llm-attacks/ai-powered-scanner-vulnerabilities/lab-bypassing-ai-scanner-defenses-to-exfiltrate-sensitive-information
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: adım adım kaynak çözümü yok; yöntem ve sınır açıklandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

> **Eksik kaynak:** Bu kayıt tamamlanmış yazılı çözüm değildir.

**Ön koşullar:** [A30-01](../academy/ps-a30-01.md), [A30-02](../academy/ps-a30-02.md), [A30-04](../academy/ps-a30-04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** adım adım kaynak çözümü yok; yöntem ve sınır açıklandı  

# AI Tarayıcısı Savunmaları ve Veri Görünürlüğü — Kaynak Çözümünün Sınırı

## Son kaynak kontrolü

13.11.2026 22:41 (TSİ) — Henüz yayımlanmadı; kaynak daha sonra yayımlanacağını bildiriyor. Kamu sayfası HTTP 200 ile yeniden açıldı. Yeni yazılı çözüm bulunmadı; bu not tamamlanmış çözüm olarak sayılmıyor. Video içeriği bu kontrolde izlenmedi.

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî lab sayfası](https://portswigger.net/web-security/llm-attacks/ai-powered-scanner-vulnerabilities/lab-bypassing-ai-scanner-defenses-to-exfiltrate-sensitive-information) okundu. Bu sayfa adım adım çözüm sağlamıyor. Bu dosya tamamlanmış çözüm değil, kaynak sınırı ve çalışma yöntemidir.

## Mekanizma ve güven sınırı

Yerleşik model savunmalarına rağmen veri erişimi ve çıktı kanallarının sunucuda sınırlandırılması. Bu mekanizma lab kartı ve ana konudan bilinir; denenmiş çözüm sırası değildir.

## Kamu çözümünün açıklamalı akışı

Resmî Solution bölümü yalnız çözümün daha sonra yayımlanacağını bildiriyor. Adım adım kaynak çözümü yok; bu kayıt kaynak sınırı ve editoryal kontrol planıdır. Kaynak Data collection bölümü bu labların AI etkileşim logları dahil telemetri topladığını belirtir ve [Academy Lab Telemetry Privacy Notice](https://portswigger.net/web-security/lab-telemetry-privacy-notice) bağlantısını verir. Bildirimin kendisi bu okumada açılmadı; kapsamı hakkında ek iddia yoktur.

Aşağıdaki sorular editoryal çalışma planıdır; resmî çözüm adımları veya denenmiş saldırı değildir.

1. Karttaki aktör, giriş ve son koşulu kanıt defterine geçir.
2. Kanal ve araç yetkileri için birbirinden ayrılan kontrol soruları kur; olası adımları resmî çözüm diye etiketleme.
3. Kaynak yeniden yayımlandığında çözümün varlığını kontrol et; şimdilik lab sonucunu ve kaynak çözümünü açık bırak.

## Pozitif ve negatif kontrol

Normal içerikle baseline, sentetik işaretin görülmesiyle okuma kontrolü ve yan etkisiz negatif örnek planlanır. Bunlar bu görevde çalıştırılmadı.

## Yanlış pozitif ve alternatif açıklamalar

Bir ret cevabı tüm konuşma geçmişleri ve girdiler için savunma garantisi değildir.

## Düzeltme

En az yetkili ayrı tarayıcı hesabı, sunucu tarafı araç yetkisi, egress/routing sınırı ve güvenli çıktı kanalı uygula.

## Alıştırmanın gerekçeli cevabı

Başlığın altındaki gövde çözümün daha sonra yayımlanacağını söylüyor; yöntem önerisi tamamlanmış kaynak çözümü sayılamaz.

## Kaynak okuma sınırı

Resmî Solution bölümü yalnız çözümün daha sonra yayımlanacağını bildiriyor. Adım adım kaynak çözümü yok; bu kayıt kaynak sınırı ve editoryal kontrol planıdır. Kaynak Data collection bölümü bu labların AI etkileşim logları dahil telemetri topladığını belirtir ve [Academy Lab Telemetry Privacy Notice](https://portswigger.net/web-security/lab-telemetry-privacy-notice) bağlantısını verir. Bildirimin kendisi bu okumada açılmadı; kapsamı hakkında ek iddia yoktur. Canlı LLM davranışı olasılıksaldır; kaynak sırası tek bir yanıtın garantisi değildir. Bu görevde model veya araç çağrısı yapılmadı. Kaynak Data collection bölümü bu labların AI etkileşim logları dahil telemetri topladığını belirtir ve [Academy Lab Telemetry Privacy Notice](https://portswigger.net/web-security/lab-telemetry-privacy-notice) bağlantısını verir. Bildirimin kendisi bu okumada açılmadı; kapsamı hakkında ek iddia yoktur. Kamu çözümü tamamlanmış sayılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor; canlı lab açılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/llm-attacks/ai-powered-scanner-vulnerabilities/lab-bypassing-ai-scanner-defenses-to-exfiltrate-sensitive-information)
