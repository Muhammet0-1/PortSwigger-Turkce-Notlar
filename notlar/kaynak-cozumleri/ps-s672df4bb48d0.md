---
id: ps-s672df4bb48d0
title: Operatör Enjeksiyonunda Kimlik Sorgusunu Ayırmak Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A12-03
- PF03
kaynaklar:
- https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-bypass-authentication
kaynak_kontrol_tarihi: '2026-11-07'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab/login/Burp/veritabanı
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A12-03](../academy/ps-a12-03.md), [PF03](../temeller/ps-pf03.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-07  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab/login/Burp/veritabanı yok  

# Operatör Enjeksiyonunda Kimlik Sorgusunu Ayırmak Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-bypass-authentication) bu anlatımın kaynağıdır. Lab açıklaması, Solution ve varsa Tip gövdesi okundu; canlı lab başlatılmadı. Exact payload, credential, kullanıcı adı ve çıkarılan değer saklanmadı.

## Mekanizma ve korunacak ilişki

String alanın query operatörü olarak yorumlanması equality koşulunu gevşetebilir; ilk eşleşmeyi oturum yapmak authentication kararını bozar.

## Kamu çözümünün açıklamalı akışı

1. Normal login baseline'ı kaydedilir.
2. Username ve password ayrı ayrı sınanır.
3. Çoklu kayıt sinyali ayrılır.
4. Hedef hesap oturumu korumalı markerla doğrulanır.

Bu akış kaynak mekanizmasını öğretir; çalıştırılmış istek veya kullanıcı işlemi değildir.

## Pozitif kontrol ret kontrolü ve alternatifler

Yanlış parola negatif, normal hesap pozitif kontroldür; önceki cookie ve ortak redirect kabuğu elenir.

Parser kabulü, sorgu değişimi, kayıt seçimi, oturum kimliği ve son etki ayrı kanıtlardır.

## Düzeltme ve tekrar sınama

Exact string şeması, tekil lookup ve ayrı parola doğrulaması kullan; bozuk/çoklu sonucu reddet.

Normal işlev regresyonda korunurken yanlış tip ve yapı fail-closed reddedilmelidir.

## Alıştırmanın gerekçeli cevabı

Sentetik fixture için çözüm:

| Satır | Girdi biçimi | Beklenen kayıt/sonuç | Kurulabilecek iddia |
|---|---|---|---|
| Normal | İki scalar alan | Tek LAB_USER; normal oturum | Pozitif baseline |
| Yanlış parola | İki scalar alan | Sıfır kayıt veya ret | Negatif baseline |
| Username yapı varyantı | Yalnız username nesne | Ürün sözleşmesinde şema reddi | Güvenli davranış |
| Password yapı varyantı | Yalnız password nesne | Ürün sözleşmesinde şema reddi | Güvenli davranış |
| İki alan yapı varyantı | İki nesne | Reddedilmeli; çoklu kayıt seçilmemeli | Tek alan gözlemleri olmadan kök neden atanamaz |

Vulnerable eğitim fixture'ında yapı varyantı çoklu kayıt sinyali üretse bile bu yalnız sorgu seçimini gösterir. LAB_TARGET_USER oturum markerı ve korumalı kaynak görülmeden bypass denmez.

## Tamamlanma ve araç koşulu

String→operatör nesnesi, çoklu eşleşme ve seçilen hesap kimliğini ayrı kanıtlamak.

Kaynak Proxy, Repeater ve browser oturumu kullanır; burada login veya credential kullanımı yoktur.

İlgili dersler: [A12-03 - Operatör Enjeksiyonunda JSON Tipi ve Kimlik Kararı](../academy/ps-a12-03.md) · [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md)

## Medya ve promosyon okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Canlı lab, login, Burp, Intruder, parola/token çıkarımı, tarama veya payload yoktur. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor. 2 community medya başlığı açılmadı; 1 promosyon başlığı kapsam dışıdır.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-bypass-authentication)
