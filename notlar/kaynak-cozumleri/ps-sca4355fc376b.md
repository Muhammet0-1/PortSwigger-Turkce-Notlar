---
id: ps-sca4355fc376b
title: NoSQL Enjeksiyonunu Kontrollü Karşılaştırmalarla Saptamak Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A12-02
kaynaklar:
- https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-detection
kaynak_kontrol_tarihi: '2026-11-07'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab/login/Burp/veritabanı
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A12-02](../academy/ps-a12-02.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-07  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab/login/Burp/veritabanı yok  

# NoSQL Enjeksiyonunu Kontrollü Karşılaştırmalarla Saptamak Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-detection) bu anlatımın kaynağıdır. Lab açıklaması, Solution ve varsa Tip gövdesi okundu; canlı lab başlatılmadı. Exact payload, credential, kullanıcı adı ve çıkarılan değer saklanmadı.

## Mekanizma ve korunacak ilişki

Kategori değeri sorgu diline birleştirilirse koşul yapısı değişebilir; etki, sunucu filtresinin aşılmasıyla beklenmeyen kayıtların dönmesidir.

## Kamu çözümünün açıklamalı akışı

1. Normal kategori isteğiyle baseline kurulur.
2. Geçersiz ve dengelenmiş varyant karşılaştırılır.
3. False ve true koşullar eşlenir.
4. Beklenmeyen kayıt markerı son etkide doğrulanır.

Bu akış kaynak mekanizmasını öğretir; çalıştırılmış istek veya kullanıcı işlemi değildir.

## Pozitif kontrol ret kontrolü ve alternatifler

Normal, false ve true sonuçları aynı oturum/cache bağlamında karşılaştırılır; tek hata injection sayılmaz.

Parser kabulü, sorgu değişimi, kayıt seçimi, oturum kimliği ve son etki ayrı kanıtlardır.

## Düzeltme ve tekrar sınama

Exact string şeması kullan, string birleştirmeyi kaldır, filtreyi sunucuda kur ve yayın koşulunu güvenilir koddan ekle.

Normal işlev regresyonda korunurken yanlış tip ve yapı fail-closed reddedilmelidir.

## Alıştırmanın gerekçeli cevabı

Sentetik çözüm tablosu:

| Satır | Girdi/işlem | Beklenen gözlem | Neden ve sınır |
|---|---|---|---|
| Baseline | LAB_CATEGORY normal değer | Yalnız yayımlanmış LAB_PUBLIC markerı | Normal işlevi kurar |
| False-control | Aynı kategori + yanlış koşul etiketi | Ürün markerı yok | Koşulun seçimi etkilediğini destekler |
| True-control | Aynı kategori + doğru koşul etiketi | Baseline markerı | Dengeli eşlenik kontroldür |
| Etki | Kapsamı genişleten koşul etiketi | LAB_UNRELEASED markerı | Ancak bu marker politika etkisini gösterir |

False ve true aynı sonucu verirse mekanizma kanıtlanmaz. True-control ile etki satırı yalnız body uzunluğunda farklıysa, anlamlı kayıt markerı görülmeden etki iddiası kurulmaz. Canlı sonuç yoktur.

## Tamamlanma ve araç koşulu

Kategori filtresindeki syntax etkisini ve görünmemesi gereken kayıt sonucunu ayrı kanıtlamak.

Kaynak Proxy, Repeater ve response-in-browser akışını anlatır; bu görev araç çalıştırmadı.

İlgili dersler: [A12-02 - Sözdizimi Enjeksiyonunda Bağlam ve Koşullu Kanıt](../academy/ps-a12-02.md)

## Medya ve promosyon okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Canlı lab, login, Burp, Intruder, parola/token çıkarımı, tarama veya payload yoktur. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor. 2 community medya başlığı açılmadı; 1 promosyon başlığı kapsam dışıdır.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-detection)
