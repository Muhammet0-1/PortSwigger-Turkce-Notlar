---
id: ps-b15
title: Upstream SOCKS DNS ve timeout yolunu ayırmak
tur: ders
seviye: orta
on_kosullar:
- B13
- B14
- PF03
- PF04
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/settings/network/connections
- https://portswigger.net/burp/documentation/desktop/settings/network/dns
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Community / Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B13](ps-b13.md), [B14](ps-b14.md), [PF03](../temeller/ps-pf03.md), [PF04](../temeller/ps-pf04.md)

**Seviye:** orta  
**Edition:** Community / Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Upstream SOCKS DNS ve timeout yolunu ayırmak

## Hedef

[B13 - User project ve configuration önceliğini çözmek](ps-b13.md) ve [B14 - Proxy listener yönlendirme ve mesaj dönüşümü](ps-b14.md) sonrasında aynı isteğin farklı ağ ayarlarıyla neden farklı servise veya kimliğe ulaştığını çöz. Burada ağ bağlantısı kurulmadı; ayarlar Community/Professional belgeleri üzerinden incelendi.

## Çıkış yolu için karar sırası

Upstream proxy kuralları sırayla değerlendirilir; ilk eşleşme kullanılır, eşleşme yoksa doğrudan bağlantı kurulabilir. Proxy host'u boş bırakılan kural da doğrudan bağlantı ifade eder. SOCKS ise TCP düzeyinde çıkışa uygulanır; HTTP upstream bağlantısı da onun içinden geçebilir. SOCKS üzerinden DNS çözümleme ayrıca seçilir. [Connections](https://portswigger.net/burp/documentation/desktop/settings/network/connections).

Özgün örnek: genel `*` kuralı kurum proxy'sine, özel `lab.example.test` kuralı doğrudan yerel lab'a yöneltiyor. Genel kural üstteyse özel satıra hiç sıra gelmeyebilir. Öğrenci timeout'u büyüterek yanlış yönlendirmeyi çözemez. Önce “hangi ilk eşleşme seçildi?” sorusuna yanıt gerekir.

Scope normal prefix'indeki wildcard yasağı ile upstream kuralının kendi eşleştirme sözdizimini karıştırma. Benzer UI alanlarının aynı parser'ı kullandığı varsayımı yanıltıcıdır. Bir kuralı başka ayar alanına kopyalamadan o alanın sözleşmesi okunur.

## DNS hangi adı hangi adrese çeviriyor

DNS ayarında sistem davranışı/IPv4/IPv6 önceliği ve host→IP override vardır; proje düzeyindedir. Cache temizleme ayrı işlemdir. [DNS settings](https://portswigger.net/burp/documentation/desktop/settings/network/dns). Adres override, URL'deki host adını veya Host başlığını otomatik olarak yeni bir ada dönüştürmüş sayılmaz.

Kurgusal `example.test` adı IPv4'te yerel servise, IPv6'da erişilemeyen başka arayüze çözülüyor olsun. Browser çalışıp Burp başarısızsa sadece uygulama kodunu suçlamak yerine çözümleme ve tercih edilen adres ailesi karşılaştırılır. DNS başarısı da doğru uygulama sürümüne ulaşıldığını tek başına kanıtlamaz; içerik veya kontrollü servis işareti gerekir.

## Timeout bir teşhis sınırıdır

Connect, normal yanıt, açık uçlu yanıt ve DNS tekrar aralıkları farklı işlevlerdir. Sıfır/boş değer ilgili beklemenin sınırsız olmasına yol açabilir. Bu, “çok hızlı timeout” anlamına gelmez. Platform authentication da application Cookie oturumundan ayrıdır; otomatik Basic/Digest/NTLM kimliği sunucuya başka bir erişim bağlamı verebilir.

Temsilî sorun: anonim erişim negatif kontrolü beklenmedik 200 dönüyor. Cookie kaldırılmış ama platform kimliği hâlâ etkin olabilir. Doğru karşılaştırma hem uygulama oturumunu hem bağlantı/HTTP kimlik doğrulamasını belgeler. Proxy credential'ını hedef web uygulamasının kullanıcısıyla eşitleme.

## Teşhis planı

Önce exact URL, çözülmüş adres ailesi, seçilen upstream/SOCKS yolu ve override düzeyini kaydet. Ardından hatanın connect öncesi, TLS veya HTTP yanıtı aşamasında olduğunu ayır. Pozitif kontrol erişilmesi beklenen tek yerel servis; negatif kontrol dış/yanlış hostun özel kuralı kullanmamasıdır. Bir ayarı değiştirirken diğerlerini sabit tut; tüm proxy ve DNS ayarlarını aynı anda değiştirirsen nedeni izleyemezsin.

<details><summary>Alıştırmalar ve çözümler</summary>

1. Genel upstream kuralı önce, özel doğrudan kural sonra. Özel hedef neden hâlâ proxy'ye gidiyor? İlk eşleşme genel satırda bulunuyor olabilir.
2. Timeout=0 neden deney süresini uzatabilir? İlgili işlev için bekleme sınırı kalkabilir.
3. Anonim kontrol çizelgesi yaz: Cookie yok, Authorization yok, platform kimliği kapalı/değerlendirilmiş, aynı hedef ve ağ yolu. Yalnız Cookie silmek bütün kimlik katmanlarını kaldırmaz.

</details>


## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Connections settings](https://portswigger.net/burp/documentation/desktop/settings/network/connections)
- [DNS settings](https://portswigger.net/burp/documentation/desktop/settings/network/dns)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/network/connections)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/network/dns)
