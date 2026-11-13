---
id: ps-sb8dc1a1a97f7
title: Kullanılmayan Endpointte Method ve Media Type Sınırını Ölçmek Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A13-02
kaynaklar:
- https://portswigger.net/web-security/api-testing/lab-exploiting-unused-api-endpoint
kaynak_kontrol_tarihi: '2026-11-07'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı API/login/Burp/lab
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A13-02](../academy/ps-a13-02.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-07  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı API/login/Burp/lab yok  

# Kullanılmayan Endpointte Method ve Media Type Sınırını Ölçmek Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/api-testing/lab-exploiting-unused-api-endpoint) kaynaktır. Lab açıklaması, Required knowledge, Solution ve varsa alt çözüm başlıkları okundu; canlı lab başlatılmadı. Exact route, payload, credential, kullanıcı, ürün/değer ve geçici token saklanmadı.

## Mekanizma ve korunacak ilişki

UI yalnız okuma operationını kullanırken aynı route eski/yazma methodu destekleyebilir; eksik authorization veya iş doğrulaması kalıcı fiyat değişimine yol açabilir.

## Kamu çözümünün açıklamalı akışı

1. Product GET endpointi belirlenir.
2. Method desteği güvenli fixture üzerinde sınıflandırılır.
3. Authentication ve media-type/body hataları sırayla çözülür.
4. LAB_PRODUCT fiyat alanı değiştirilir.
5. Product ve checkout final-state markerları karşılaştırılır.

Bu akış kaynak mekanizmasını öğretir; çalıştırılmış request veya kullanıcı işlemi değildir.

## Pozitif kontrol ret kontrolü ve alternatifler

Authsuz ret, yanlış media type, eksik alan, sınır dışı fiyat ve normal fiyat pozitif/negatif kontrollerdir.

Discovery, parser davranışı, authentication, authorization ve final-state ayrı kanıtlardır.

## Düzeltme ve tekrar sınama

Kullanılmayan methodu kaldır; method allowlist, object/function authorization, exact schema ve iş aralığı uygula; fiyat otoritesini güvenilir backendde tut.

Normal API işlevi korunurken yetkisiz method, alan, nesne ve sürüm fail-closed reddedilmelidir.

## Alıştırmanın gerekçeli cevabı

| Method | Auth | Media type/body | Beklenen |
|---|---|---|---|
| GET | gerekli ürün politikası | body yok | LAB_PRICE okunur |
| OPTIONS | ürün politikasına uygun | body yok | Yalnız destek metadata'sı |
| State-changing | zorunlu | yanlış tip | Açık 415/şema reddi |
| State-changing | zorunlu | exact JSON + LAB_PRICE | Yalnız yetkili rolde değişim |

200 response yerine ürün ve checkout oracleının ikisi de yeni LAB_PRICE değerini göstermelidir; aksi hâlde kalıcı etki kanıtlanmaz.

## Tamamlanma ve araç koşulu

UI'nin kullanmadığı operationı method, authentication, media type, body schema ve kalıcı fiyat etkisi kapılarıyla ayırmak.

Kaynak Repeater ve alışveriş akışını kullanır; bu görev ürün, fiyat veya sipariş değiştirmedi.

İlgili dersler: [A13-02 - HTTP Method Media Type ve Gizli Endpoint Davranışını Karşılaştırmak](../academy/ps-a13-02.md)

## Medya ve promosyon okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Canlı lab, login, Burp, Intruder/Scanner, silme, fiyat/checkout, reset, tarama veya payload yoktur. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor. 3 community medya başlığı açılmadı; 1 promosyon kapsam dışıdır.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/api-testing/lab-exploiting-unused-api-endpoint)
