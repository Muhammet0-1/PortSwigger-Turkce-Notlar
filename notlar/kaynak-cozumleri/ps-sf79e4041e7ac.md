---
id: ps-sf79e4041e7ac
title: Path Delimiter Ayrışmasında Cache Etkisini İzlemek Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A14-02
kaynaklar:
- https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-path-delimiters
kaynak_kontrol_tarihi: '2026-11-07'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı cache/CDN/login/Burp/lab
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A14-02](../academy/ps-a14-02.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-07  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı cache/CDN/login/Burp/lab yok  

# Path Delimiter Ayrışmasında Cache Etkisini İzlemek Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-path-delimiters) kaynaktır. Lab açıklaması, Required knowledge, Solution ve alt çözüm başlıkları okundu; canlı lab başlatılmadı. Exact route, delimiter/payload, credential, kullanıcı, geçici host/cache-buster, secret ve CSRF değeri saklanmadı.

## Mekanizma ve korunacak ilişki

Origin bir karakteri path sonlandırıcısı sayarken cache onu yolun devamı sayarsa origin özel endpointi, cache ise sonraki statik-görünümlü suffix'i seçebilir.

## Kamu çözümünün açıklamalı akışı

1. Özel endpoint baseline'ı kaydedilir.
2. Tek bir LAB_DELIMITER adayının origin endpoint eşdeğerliği doğrulanır.
3. Aynı representationın cache kuralına girişi ve gerçek request-target kaydedilir.
4. LAB_TARGET_ACTOR candidate URL'yi açarak LAB_TARGET_SECRET içeren yanıtın cache'e girmesine neden olur.
5. Farklı aktör secretı ortak kayıttan alır; resmî submit ve lab tamamlanma markerı ayrı doğrulanır.

Bu akış kaynak mekanizmasını öğretir; çalıştırılmış request, kurban etkileşimi veya kullanıcı işlemi değildir.

## Pozitif kontrol ret kontrolü ve alternatifler

Delimiter yok, yanlış delimiter, encoded representation, farklı buster ve oturumsuz ikinci aktör kontrolleri gerekir. Delimiter sinyali sızıntı değildir.

Origin eşdeğerliği, cache saklama, farklı aktör açıklaması, secret/token kullanımı ve resmî final-state ayrı kanıtlardır.

## Düzeltme ve tekrar sınama

Origin ve cache delimiter/decode politikasını aynılaştır; kişisel route'u cache dışı yap; beklenmeyen path-info'yu reddet ve eski kayıtları purge et.

Normal public caching korunurken kişisel route, encoded/delimiter varyantları ve eski kayıt davranışı fail-closed sınanmalıdır.

## Alıştırmanın gerekçeli cevabı

| Adım | Browser ve gönderilen request-target | Cache yorumu | Origin yorumu | Secret / submit sonucu |
|---|---|---|---|---|
| Baseline | `LAB_PRIVATE_PATH`; gönderim kaydı aynı etiketi gösterir | Dinamik/cache-dışı aday | Özel endpoint | Kendi markerı; hedef secret değil |
| Delimiter adayı | `LAB_PRIVATE_PATH + LAB_DELIMITER + LAB_STATIC_MARKER`; gerçek request-target ayrıca kaydedilir | Statik kural adayı; MISS/HIT ayrı ölçülür | LAB_DELIMITER sonrasında aynı özel endpoint adayı | Henüz etki yok |
| İlk hedef teslimi | Benzersiz `LAB_TARGET_CACHE_KEY` ile aynı sembolik yapı | LAB_TARGET_ACTOR yanıtı ortak kayda girer | LAB_TARGET_ACTOR özel endpointi | LAB_TARGET_SECRET cache'e düşme adayı |
| Farklı aktör okuması | Aynı gönderilmiş request-target | Aynı key üzerinde yeniden kullanım | Origin çağrısı olmadan da yanıt gelebilir | LAB_TARGET_SECRET görülür; gizlilik etkisi |
| Resmî submit | Cache candidate'ından ayrı resmî submit isteği | Cache kanıtı değil | Tamamlanma endpointi | Secret kabul edilir ve lab markerı değişir |

Bu satırlar gönderilmiş istek değildir. Literal delimiter, kaynak kullanıcı adı, credential, route ve secret burada tutulmaz; browser görünümü gerçek request-target'ın kanıtı sayılmaz.

## Tamamlanma ve araç koşulu

Origin delimiter davranışı ile cache static-extension kuralını ayırıp LAB_TARGET_ACTOR yanıtındaki LAB_TARGET_SECRET değerini resmî tamamlanma adımına bağlamak.

Kaynak Repeater, delimiter listesi ve Exploit server kullanır; burada delimiter isteği, kurban trafiği, secret okuma veya submit yoktur.

İlgili dersler: [A14-02 - Yol Eşleme Ayırıcı ve Kod Çözme Ayrışmalarını İzlemek](../academy/ps-a14-02.md)

## Medya ve promosyon okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Canlı lab, login, Burp, kurban isteği, cache doldurma, secret/token çıkarma, submit, e-posta değişikliği, tarama veya payload yoktur. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor. Community medya başlığı yoktur; 1 promosyon başlığı kapsam dışıdır.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/web-cache-deception/lab-wcd-exploiting-path-delimiters)
