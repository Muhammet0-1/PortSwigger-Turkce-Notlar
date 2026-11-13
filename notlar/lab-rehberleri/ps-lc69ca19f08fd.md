---
id: ps-lc69ca19f08fd
title: Zaman Duyarlı Reset Tokenında Eşitlik ile Nedeni Ayırmak
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A09-02
- A09-03
- A09-04
kaynaklar:
- https://portswigger.net/web-security/race-conditions/lab-race-conditions-exploiting-time-sensitive-vulnerabilities
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A09-02](../academy/ps-a09-02.md), [A09-03](../academy/ps-a09-03.md), [A09-04](../academy/ps-a09-04.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab yok  

# Zaman Duyarlı Reset Tokenında Eşitlik ile Nedeni Ayırmak

## Lab kartı ve hedef

**Resmî başlık:** Exploiting time-sensitive vulnerabilities  
**Seviye:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/race-conditions/lab-race-conditions-exploiting-time-sensitive-vulnerabilities)

Kaynak bu labı paylaşılan durum yarışı içermeyen, hassas zamanlamayla görünür olan bir token üretim kusuru olarak tanımlar. Tamamlanma belirtilen hedef hesabın reset akışı, o hesaba giriş ve admin panelinde belirtilen kullanıcı silme koşuludur. İki tokenın eşitliği tek başına üretim algoritmasını ispatlamaz.

Ön koşullar: [A09-02 - Yarış Hipotezini Başlangıç Ölçümü ve Kanıtla Sınamak](../academy/ps-a09-02.md) · [A09-03 - Uç Nokta Sayısı Session Kilidi ve Ara Nesne Durumunu Ayırmak](../academy/ps-a09-03.md) · [A09-04 - Zaman Duyarlı Token ve Atomik Önleme Sınırlarını Kurmak](../academy/ps-a09-04.md)

## Önce kendi modelini kur

1. Sabit uzunluklu farklı tokenlar güvenli rastgeleliği kanıtlar mı?
2. Aynı session içindeki seri davranış ile token üretim kusuru nasıl ayrı incelenir?
3. Zamana yakın iki eşit token, iç girdinin mutlaka timestamp olduğunu kanıtlar mı?

Başlangıç durumu, ortak kayıt anahtarı, değişen tek koşul ve beklenen son invariantı yaz. Ardışık kontrol ile karşılaştırılan denemenin eşdeğer başlangıçta olduğundan emin olunmadan zamanlama çıkarımı yapılamaz. Yanıt kodu/mesajı, kalıcı iş etkisi ve labın tamamlanma koşulu ayrı alanlardır.

## Artan ipuçları

> **Tip:** İpucu 1
> Tokenın görünümü, üretim girdisinin güvenlik niteliğini tek başına söylemez.

> **Tip:** İpucu 2
> Session handler ve kilidin yaşam süresi, isteklerin yürütmesini etkileyebilir.

> **Tip:** İpucu 3
> Tokenın kullanıcıya/amaç/talebe bağlanması ile tokenların benzersizliği ayrı sözleşmelerdir.

## Deney defterindeki kanıt ayrımı

| Alan | Bu notta bilinen | Kullanıcının çalışmasında doldurulacak |
|---|---|---|
| Kaynak | Kamu HTML açıklaması ve çözümü okundu | Kullanılan lab ve ürün sürümü |
| Baseline | Kaynakta beklenen normal davranış | Gerçek başlangıç ve gözlem |
| Sapma | Çözümün anlattığı aday mekanizma | İstek/sonuç bağı ve ret kontrolleri |
| Son etki | Resmî tamamlanma koşulu | Gerçek kalıcı etki ve sınırı |
| İlerleme | Kullanıcı ve hesap bilinmiyor | Kullanıcının kendi beyanı/kanıtı |

Bu satırlar boş bir lab çalışmasını yapılmış gibi göstermez. Genel yerel örnek [AP06 - Yarış Durumu Atomik Kapasite ve Idempotency Uygulaması](../uygulamalar/ps-ap06.md), kapasite ve idempotency sözleşmesini sınar; bu labın HTTP, token, e-posta veya hesap davranışını doğrulamaz.

## Alıştırma

İki yanıt aynı sürede geldi ve iki token eşit. Kesin çıkarım ile hipotezi ayır.

Gerekçeni yazdıktan sonra [ayrı kaynak çözümüne](../kaynak-cozumleri/ps-sc69ca19f08fd.md) geç.

## Araç ve okuma sınırı

Kaynak lab Burp Suite 2023.9 veya üstünü belirtir. Bu kaynak alt sınırıdır; kullanıcının kurulu sürümü/editionı gözlenmedi. Repeater grubu Community ve Professional belgelerinde bulunur; Professional custom action ayrı kolaylıktır.

Kamu açıklaması ve varsa Tip/Hint/Note ile Solution okundu; bağlantılı community videoları izlenmedi. Gerçek lab başlatılmadı, giriş yapılmadı ve çözüm uygulanmadı. Rehberin varlığı solved durumu değildir.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/race-conditions/lab-race-conditions-exploiting-time-sensitive-vulnerabilities)
