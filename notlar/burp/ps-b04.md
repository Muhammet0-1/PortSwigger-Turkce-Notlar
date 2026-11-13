---
id: ps-b04
title: Tarayıcı proxy ve TLS trafiğini izlemek
tur: ders
seviye: orta
on_kosullar:
- B03
- PF04
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/burps-browser
- https://portswigger.net/burp/documentation/desktop/external-browser-config
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Community / Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B03](ps-b03.md), [PF04](../temeller/ps-pf04.md)

**Seviye:** orta  
**Edition:** Community / Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Tarayıcı proxy ve TLS trafiğini izlemek

## Hedef ve ön koşul

Bir istek görünmediğinde “Burp çalışmıyor” demek yerine isteğin hangi bağlantıda kaybolduğunu belirle. DNS/TLS/proxy temel modeli ve [B03 - Scope kurallarını izin sınırına çevirmek](ps-b03.md) ön koşuldur. Bu ders CA yüklemez, tarayıcı ayarı değiştirmez ve bir hedefe bağlanmaz.

## İki bağlantılı model

Tarayıcı bir HTTP mesajı üretir; proxy Burp üzerinden hedefe ulaşır. HTTPS incelemesinde tarayıcı→Burp ile Burp→hedef TLS bağlamlarını birbirinden ayır. Tarayıcıya sunulan sertifikaya güvenmek, hedef uygulamanın yetki kontrolünün doğru olduğunu göstermez. Aynı şekilde history'deki bir TLS işareti bütün zincirin güvenli olduğunun denetimi değildir.

```mermaid
sequenceDiagram
    participant T as Eğitim tarayıcısı
    participant B as Burp listener
    participant U as Yetkili yerel uygulama
    T->>B: Proxy üzerinden istek
    Note over T,B: Tarayıcı proxy ve CA güveni
    B->>U: Hedefe ayrı bağlantı
    Note over B,U: DNS, hedef TLS, upstream koşulu
    U-->>B: Yanıt
    B-->>T: Tarayıcıya iletilen yanıt
```

## Dahili ve dış tarayıcı

Burp'ün Chromium tabanlı tarayıcısı proxy/HTTPS kullanımına hazır gelir; Proxy > Intercept içinden açılır. Dış tarayıcı kullanılırsa listener, tarayıcı proxy ayarı, bağlantı kontrolü ve Burp CA güveni ayrı adımlardır. [Burp browser](https://portswigger.net/burp/documentation/desktop/tools/burps-browser), [dış tarayıcı](https://portswigger.net/burp/documentation/desktop/external-browser-config). Bu yüzden ilk öğretim kontrolünde dahili tarayıcıyla aynı davranışın oluşup oluşmadığı anlamlı karşılaştırmadır; bir kurulum emri değildir.

## Katman katman teşhis

Kurgusal gözlem: yerel `example.test` sayfası dış tarayıcıda açılıyor ama history boş. Önce ekrandaki history filtresini sıfırlama fikrini değerlendir; ardından trafiğin gerçekten ilgili proxy/listener'a yönlenip yönlenmediğini kontrol et. Sayfa cache'den gelmiş olabilir. İstek yalnız HTTP'de görünüyorsa HTTPS proxy veya CA/TLS katmanı farklıdır. İstek Intercept'te bekliyorsa browser'ın dönmemesi sunucu arızası değildir.

Pozitif kontrol aynı yetkili küçük sayfanın tek yenilemesidir; negatif kontrol farklı profildeki trafiğin test profiline karışmamasıdır. Cache, service worker, upstream proxy ve TLS hatası alternatif açıklama olarak not edilir. Bu katmanlardan biri hakkında kanıt olmadan sertifika doğrulamasını topluca kapatmak teşhis değildir.

Burp browser hata verirse resmî **Health check for Burp's browser** aracı bir teşhis yolu sunar. Sağlık kontrolünün başarısı uygulamanın güvenlik testinin başarısı sayılmaz. Browser-powered scanning ayrı Scanner ve edition koşulları taşır; dahili tarayıcının varlığı Community'de otomatik audit bulunduğunu göstermez.

<details><summary>Alıştırmalar ve gerekçeli çözüm</summary>

1. Browser'da sürekli yüklenme, Intercept'te bekleyen tek istek var. İlk açıklama? Burp mesajı henüz bırakmamış; önce kuyruk durumuna bakılır.
2. HTTP history dolu ama TLS hatası var. “Proxy yönlendirmesi kesinlikle yok” denir mi? Hayır; trafik kısmen yönlenmiş olabilir, iki TLS ayağı ayrı değerlendirilir.
3. Bir teşhis kaydı yaz. “Profil A, tek yerel GET, filter kapalı, listener hedefi kaydedildi, Intercept kuyruğu boş/dolu.” Bu bilgiler hangi katmanın elendiğini gösterir; gerçek cookie eklemek gerekmez.

</details>

Mevcut ayrıntı: Kurulum Firefox FoxyProxy ve CA Sertifikası (bu derleme dışında)

## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Burp's browser](https://portswigger.net/burp/documentation/desktop/tools/burps-browser)
- [Configuring Burp to work with an external browser](https://portswigger.net/burp/documentation/desktop/external-browser-config)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/burps-browser)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/external-browser-config)
