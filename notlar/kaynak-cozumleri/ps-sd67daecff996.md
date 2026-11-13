---
id: ps-sd67daecff996
title: REST URL SSPPde Normalizasyon Sürüm ve Alan Zinciri Çözümü
tur: kaynak açıklaması
seviye: expert
on_kosullar:
- A13-05
kaynaklar:
- https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-rest-url
kaynak_kontrol_tarihi: '2026-11-07'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı API/login/Burp/lab
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A13-05](../academy/ps-a13-05.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-07  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı API/login/Burp/lab yok  

# REST URL SSPPde Normalizasyon Sürüm ve Alan Zinciri Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-rest-url) kaynaktır. Lab açıklaması, Required knowledge, Solution ve varsa alt çözüm başlıkları okundu; canlı lab başlatılmadı. Exact route, payload, credential, kullanıcı, ürün/değer ve geçici token saklanmadı.

## Mekanizma ve korunacak ilişki

Dış değer path segmenti olarak encode edilmeden eklenirse normalizasyon resource, API definition veya version segmentini değiştirebilir; farklı sürüm hassas alanı expose edebilir.

## Kamu çözümünün açıklamalı akışı

1. Query/path yerleşimi response sınıflarıyla ayrılır.
2. Dot ve parent segment davranışı base sınırıyla incelenir.
3. Kamu çözümü API definition route'unu bulur.
4. Field parametresi ve sürüm farkı ayrı denenir.
5. LAB_PRIVATE_VALUE normal recovery akışında yeni parola kurmak için tüketilir; LAB_ADMIN oturumu açılır; admin panelinde LAB_TARGET_OBJECT üzerindeki son işlem ve lab tamamlanma markerı ayrı doğrulanır.

Bu akış kaynak mekanizmasını öğretir; çalıştırılmış request veya kullanıcı işlemi değildir.

## Pozitif kontrol ret kontrolü ve alternatifler

Normal/dot eşdeğeri, parent ret, bilinmeyen definition, current/legacy sürüm, public/private field ve yanlış değer ayrı kontrollerdir.

Discovery, parser davranışı, authentication, authorization ve final-state ayrı kanıtlardır.

## Düzeltme ve tekrar sınama

Path segmentlerini yapılandırılmış API ile encode et; base ve sürümü güvenilir configte sabitle; canonical path allowlisti, iç API authz ve tek kullanımlık recovery değeri uygula.

Normal API işlevi korunurken yetkisiz method, alan, nesne ve sürüm fail-closed reddedilmelidir.

## Alıştırmanın gerekçeli cevabı

| Satır | Canonical iç route beklentisi | Ret/kanıt sınırı |
|---|---|---|
| Normal | vCurrent/users/LAB_USER | Baseline |
| Dot | Normal ile aynı | Yalnız normalizasyon |
| Parent | Base dışına çıkmaz | Açık ret |
| Definition | Yalnız izinli belge route'u | Belge bulmak etki değildir |
| Version | vCurrent sabit kalır | İstemci legacy seçememeli |
| Field | LAB_PUBLIC_FIELD allowlisti | Private alan ve yanlış değer reddi |
| Recovery-consumption | LAB_PRIVATE_VALUE bir kez normal recovery akışında tüketilir | LAB_ADMIN için yeni oturum açılabilir; değer tek başına authentication değildir |
| Final-effect | LAB_ADMIN oturumu → admin paneli → LAB_TARGET_OBJECT son işlemi | Lab tamamlanma markerı değişir; bu görev işlemi çalıştırmadı |

Vulnerable kaynak akışında bu kapılar aşılabilir; notta gerçek traversal dizisi veya reset değeri saklanmaz. LAB_ADMIN oturumu ve LAB_TARGET_OBJECT üzerindeki resmî son işlem doğrulanmadan lab tamamlanmış sayılmaz.

## Tamamlanma ve araç koşulu

Dış scaların iç REST path'e yerleşimini, normalizasyonu, API tanımını, sürüm farkını ve son iş etkisini kademeli kanıtlamak.

Kaynak Repeater, API tanımı, sürüm ve recovery akışını kullanır; burada path denemesi, token veya hesap işlemi yoktur.

İlgili dersler: [A13-05 - SSPP REST Yolu Yapısal Veri ve Savunma Sınırları](../academy/ps-a13-05.md)

## Medya ve promosyon okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Canlı lab, login, Burp, Intruder/Scanner, silme, fiyat/checkout, reset, tarama veya payload yoktur. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor. 3 community medya başlığı açılmadı; 1 promosyon kapsam dışıdır.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-rest-url)
