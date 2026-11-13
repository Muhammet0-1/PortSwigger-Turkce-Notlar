---
id: ps-s96e1e10f80cd
title: Mass Assignmentta Görünen ve Yazılabilir Alanı Ayırmak Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A13-03
kaynaklar:
- https://portswigger.net/web-security/api-testing/lab-exploiting-mass-assignment-vulnerability
kaynak_kontrol_tarihi: '2026-11-07'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı API/login/Burp/lab
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A13-03](../academy/ps-a13-03.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-07  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı API/login/Burp/lab yok  

# Mass Assignmentta Görünen ve Yazılabilir Alanı Ayırmak Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/api-testing/lab-exploiting-mass-assignment-vulnerability) kaynaktır. Lab açıklaması, Required knowledge, Solution ve varsa alt çözüm başlıkları okundu; canlı lab başlatılmadı. Exact route, payload, credential, kullanıcı, ürün/değer ve geçici token saklanmadı.

## Mekanizma ve korunacak ilişki

Framework write body'deki bilinmeyen property'yi domain nesnesine bağlarsa istemci response'ta gördüğü hassas iş alanını değiştirebilir.

## Kamu çözümünün açıklamalı akışı

1. Normal checkout ve yetersiz kredi baseline'ı kurulur.
2. GET ve POST JSON alanları karşılaştırılır.
3. Response-only LAB_HIDDEN_FIELD write body'ye eklenir.
4. Yanlış tip işlenme sinyali; geçerli tip davranış sinyali verir.
5. Değiştirilmiş POST /api/checkout kaynak mekanizmasına uygun geçerli değerle gönderilir; yalnız bu isteğin başarılı iş sonucu ve lab tamamlanma markerı son etkiyi doğrular.

Bu akış kaynak mekanizmasını öğretir; çalıştırılmış request veya kullanıcı işlemi değildir.

## Pozitif kontrol ret kontrolü ve alternatifler

Unknown property reddi, yanlış tip, zararsız geçerli değer, başka nesne/tenant ve final total ayrı kontrollerdir.

Discovery, parser davranışı, authentication, authorization ve final-state ayrı kanıtlardır.

## Düzeltme ve tekrar sınama

Read model ile write DTO'yu ayır; property allowlist ve alan-level authorization uygula; fiyat/indirim otoritesini sunucuda hesapla.

Normal API işlevi korunurken yetkisiz method, alan, nesne ve sürüm fail-closed reddedilmelidir.

## Alıştırmanın gerekçeli cevabı

| Adım | Sentetik değer | Beklenen |
|---|---|---|
| Read-field | LAB_HIDDEN_FIELD response'ta var | Yalnız görünürlük |
| Write allowlist | Alan normal POST'ta yok | Yazma izni hâlâ bilinmiyor |
| Wrong-type | LAB_HIDDEN_FIELD nesne/string | Şema reddi; işlenme sinyali olabilir |
| Valid-type | Zararsız sınır içi değer | Yetkisizse yine ret |
| Baseline-final | Değiştirilmemiş normal checkout | Yetersiz-kredi markerı; etki henüz yok |
| Modified POST | POST /api/checkout + LAB_HIDDEN_FIELD için kaynakla uyumlu etki değeri | Başarılı iş sonucu ve lab tamamlanma markerı yalnız burada değişir |

Geçerli tip 200 verse bile değiştirilen POST /api/checkout son iş sonucunu değiştirmeden mass assignment etkisi kanıtlanmaz. Baseline normal checkout yalnız karşılaştırmadır; son etki değildir.

## Tamamlanma ve araç koşulu

GET response alanından aday property çıkarma ile POST'ta yetkisiz kalıcı iş etkisini ayrı kanıtlamak.

Kaynak Proxy, Repeater ve checkout kullanır; burada sepet, indirim, kredi veya sipariş değiştirilmedi.

İlgili dersler: [A13-03 - Gizli Parametre Mass Assignment ve Alan Yetkisini Ayırmak](../academy/ps-a13-03.md)

## Medya ve promosyon okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Canlı lab, login, Burp, Intruder/Scanner, silme, fiyat/checkout, reset, tarama veya payload yoktur. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor. 3 community medya başlığı açılmadı; 1 promosyon kapsam dışıdır.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/api-testing/lab-exploiting-mass-assignment-vulnerability)
