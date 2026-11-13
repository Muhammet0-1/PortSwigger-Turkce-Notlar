---
id: ps-sab415aa18d70
title: API Dokümantasyonundan Yetkili İşlem Sınırını Kurmak Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A13-01
- A13-02
kaynaklar:
- https://portswigger.net/web-security/api-testing/lab-exploiting-api-endpoint-using-documentation
kaynak_kontrol_tarihi: '2026-11-07'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı API/login/Burp/lab
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A13-01](../academy/ps-a13-01.md), [A13-02](../academy/ps-a13-02.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-07  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı API/login/Burp/lab yok  

# API Dokümantasyonundan Yetkili İşlem Sınırını Kurmak Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/api-testing/lab-exploiting-api-endpoint-using-documentation) kaynaktır. Lab açıklaması, Required knowledge, Solution ve varsa alt çözüm başlıkları okundu; canlı lab başlatılmadı. Exact route, payload, credential, kullanıcı, ürün/değer ve geçici token saklanmadı.

## Mekanizma ve korunacak ilişki

Erişilebilir dokümantasyon gizli operationı ve şemayı açığa çıkarabilir; zafiyet ancak operation nesne/işlem authorizationı olmadan kalıcı etki üretirse oluşur.

## Kamu çözümünün açıklamalı akışı

1. Normal UI isteği endpoint ailesini gösterir.
2. Base path kamu dokümantasyonuna kadar daraltılır.
3. Operationın method ve parametre sözleşmesi okunur.
4. LAB_TARGET_OBJECT için işlem gönderilir ve final-state doğrulanır.

Bu akış kaynak mekanizmasını öğretir; çalıştırılmış request veya kullanıcı işlemi değildir.

## Pozitif kontrol ret kontrolü ve alternatifler

Belge görünürlüğü, operation çağrısı, authorization ve kalıcı silme ayrı kayıttır. Kendi LAB_OBJECT pozitif, başka nesne ret kontrolüdür.

Discovery, parser davranışı, authentication, authorization ve final-state ayrı kanıtlardır.

## Düzeltme ve tekrar sınama

Belge görünürlüğünü politika ile koru; operationı kaldır veya her nesne için sunucu authorizationı uygula; destructive işlem audit ve yeniden doğrulama taşısın.

Normal API işlevi korunurken yetkisiz method, alan, nesne ve sürüm fail-closed reddedilmelidir.

## Alıştırmanın gerekçeli cevabı

| Alan | Sentetik çözüm |
|---|---|
| Route | LAB_DOC içindeki /objects/{id} operationı |
| Method | Belgenin state-changing methodu |
| Auth | LAB_SESSION; varlığı nesne izni değildir |
| Object | LAB_TARGET_OBJECT |
| Beklenen ret | Yetkisiz nesnede 403 benzeri ret ve değişmeyen durum |
| Son kanıt | Hedef fixture'ın final-state markerı değişir |

Dokümanın açılması yalnız keşiftir; son satır olmadan etki kanıtlanmaz.

## Tamamlanma ve araç koşulu

Exposed dokümantasyonu bulma ile state-changing operationın gerçekten yetkili ve etkili olmasını ayırmak.

Kaynak Burp browser, Proxy, Repeater ve interaktif belgeyi kullanır; bu görev istek veya silme yapmadı.

İlgili dersler: [A13-01 - API Keşfinde Dokümantasyon ve Endpoint Envanterini Ayırmak](../academy/ps-a13-01.md) · [A13-02 - HTTP Method Media Type ve Gizli Endpoint Davranışını Karşılaştırmak](../academy/ps-a13-02.md)

## Medya ve promosyon okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Canlı lab, login, Burp, Intruder/Scanner, silme, fiyat/checkout, reset, tarama veya payload yoktur. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor. 3 community medya başlığı açılmadı; 1 promosyon kapsam dışıdır.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/api-testing/lab-exploiting-api-endpoint-using-documentation)
