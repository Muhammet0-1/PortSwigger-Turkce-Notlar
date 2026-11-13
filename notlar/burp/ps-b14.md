---
id: ps-b14
title: Proxy listener yönlendirme ve mesaj dönüşümü
tur: ders
seviye: orta
on_kosullar:
- B04
- B13
- PF04
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/settings/tools/proxy
- https://portswigger.net/burp/documentation/desktop/external-browser-config/check-listener
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Community / Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B04](ps-b04.md), [B13](ps-b13.md), [PF04](../temeller/ps-pf04.md)

**Seviye:** orta  
**Edition:** Community / Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Proxy listener yönlendirme ve mesaj dönüşümü

## Amaç

[B04 - Tarayıcı proxy ve TLS trafiğini izlemek](ps-b04.md) ve [B13 - User project ve configuration önceliğini çözmek](ps-b13.md) temelinden listener'ın nerede dinlediğini, isteği nereye taşıdığını ve hangi baytları değiştirdiğini ayır. Community/Professional belgeleri temel alınmıştır. Burada listener açılmadı; örnek adresler yerel tasarımdır.

## Dinleme adresi ile hedef farklıdır

Varsayılan listener loopback üzerinde 8080 kullanır. Bind adresi Burp'e kimin bağlanabileceğini; request handling host/port yönlendirmesi Burp'ün mesajı nereye göndereceğini belirler. Listener HTTP/2 seçimi browser→Burp ayağıyla ilgilidir; upstream HTTP/2 seçimini değiştirmez. [Listener kontrolü](https://portswigger.net/burp/documentation/desktop/external-browser-config/check-listener), [Proxy ayarları](https://portswigger.net/burp/documentation/desktop/settings/tools/proxy).

Sentetik masaüstü düzeninde yalnız aynı makinedeki test browser'ı gerekiyorsa loopback yeterlidir. “Trafik gelmiyor” diye bütün arayüzlere bind etmek farklı bir erişim alanı açar; portun başka uygulamada olması veya browser'ın yanlış proxy kullanması daha önce incelenmelidir. `Running` durumunun açık olması hedef uygulamanın ulaşılabilirliğini kanıtlamaz.

## Yönlendirme bir isim değiştirme işlemi değildir

Kurgusal istekte bağlantı hedefi `training-a.test`, HTTP Host değeri `training-a.test` olsun. Listener redirect ile bağlantı `training-b.test` adresine taşınırsa Host başlığı aynı kalabilir. Yeni sunucu sanal host seçimini bu başlıkla yapıyorsa yanıt yanlış uygulamadan gelebilir. Force TLS ve invisible proxying de farklı bağlantı gereksinimleri içindir; genel “hata giderme” düğmeleri olarak kullanılmamalıdır.

Pozitif kontrol hedef, port ve protokol üçlüsünün planlanan yerel servise ait olması; negatif kontrol ilgisiz hostun kuraldan etkilenmemesidir. Host, DNS ve TLS SNI birbirine benzer isim taşısa da ayrı alanlardır.

## Aracın değiştirdiği mesajı tanı

Interception kuralları mesajı bekletir; match-and-replace mesajı dönüştürür; response modification browser'a farklı HTML verebilir. History'de original, edited ve auto-modified görünüm seçimi vardır. Bir input alanının browser'da düzenlenebilir hale gelmesi, sunucunun doğrulamayı kaldırdığı anlamına gelmez. Örnek: disabled alanı görünür yaptın fakat sunucu yine reddetti; bu istemci kontrolünün atlandığını, sunucu kontrolünün sürdüğünü gösterebilir.

Content-Length veya gövde sonu düzeltmeleri de gönderimi etkiler. Deney kaydında “elle değişen alan” ile “Burp dönüşümü” ayrı tutulmalıdır. Bir kaynakta kullanılan özel dönüşüm ayarını, bütün projelerde sürekli açık varsayma.

## History boşken trafik sürebilir

TLS passthrough, bağlantıyı çözmeden geçirir; Proxy history/intercept HTTP ayrıntılarını göstermez. Bu nedenle kapsam dışı passthrough ile isteği düşürme farklıdır: biri aktarır, öteki engeller. Ayrıca history logging kapalıysa kayıt eksikliği bağlantının yokluğu değildir. Bu derste passthrough bir koruma atlatma deneyi olarak uygulanmadı; gözlem sınırı olarak öğretiliyor.

<details><summary>Alıştırmalar ve çözümler</summary>

1. Listener HTTP/2'yi kapattın; hedefle HTTP/2 kesin kapandı mı? Hayır, iki bağlantı ayağı ayrı.
2. Browser sayfayı açıyor, history boş; ilk alternatifler? Yanlış listener/profil, history logging, filtre veya TLS passthrough.
3. Yönlendirme deneyine üç kayıt ekle: browser hedefi, Burp bağlantı hedefi, Host/SNI değerleri. Bunların ayrılması yanlış sanal host yanıtını gerçek uygulama davranışı sanmayı önler.

</details>


## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Proxy settings](https://portswigger.net/burp/documentation/desktop/settings/tools/proxy)
- [Check that Burp's proxy listener is active](https://portswigger.net/burp/documentation/desktop/external-browser-config/check-listener)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/tools/proxy)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/external-browser-config/check-listener)
