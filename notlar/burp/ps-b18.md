---
id: ps-b18
title: Cookie jar ile hesap ve oturum bağlamını korumak
tur: ders
seviye: orta
on_kosullar:
- B06
- B13
- PF03
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/settings/sessions
- https://portswigger.net/burp/documentation/desktop/settings/sessions/session-handling-rules
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Community / Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B06](ps-b06.md), [B13](ps-b13.md), [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Community / Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Cookie jar ile hesap ve oturum bağlamını korumak

## Öğrenme hedefi

[B06 - Repeater ile tek değişkenli istek deneyi](ps-b06.md) ve [B13 - User project ve configuration önceliğini çözmek](ps-b13.md) sonrasında editördeki Cookie ile gerçekten gönderilen Cookie'nin neden farklı olabileceğini açıkla. Cookie/session ön bilgisi gerekir. Kaynak Community/Professional etiketlidir; kullanıcı projesinde kural veya cookie değiştirilmedi.

## Depolama ile kullanma farklı adımlar

Cookie jar Burp araçlarının ortak cookie deposudur. Varsayılan olarak Proxy trafiğinden güncellenir; başka araçlar ayrıca seçilebilir. Proxy tarafında browser istekleri de mevcut cookie'leri sağlayabilir. Domain/path sınırları dikkate alınır, fakat depoda bulunmak tek başına her isteğe eklenmek değildir: session rule veya macro kullanımı gerekir. Crawl kendi cookiesiyle çalışabilir ve jar'ı güncellemez. [Sessions](https://portswigger.net/burp/documentation/desktop/settings/sessions#cookie-jar).

Bu model üç ayrı soruyu gerektirir: değer nereden öğrenildi, depoda hangisi duruyor, hangi kural onu hangi isteğe taşıdı? “Browser'da A ile giriş yaptım” bu üçünün cevabı değildir.

## İki hesaplı sentetik karşıörnek

Yerel eğitim uygulamasında A ve B hesapları aynı host/path için `session` cookie'si kullanıyor. Burp jar'da en son B oturumunun temsilî `S_B` değerini tutuyor olsun. Repeater sekmesinde A'nın `S_A` değeri var; kural gönderimden önce jar'daki session'ı ekliyor. Sonuçta B isteği gönderilmiş olabilir. Bu örnekte S_A/S_B sadece semboldür, gerçek token değildir.

| Aşama | Beklenen kayıt | Yanlış çıkarım |
|---|---|---|
| Taslak | Cookie=S_A | Kesin A adına gönderildi |
| Kural sonrası | Cookie=S_B | Yetkilendirme kendiliğinden atlandı |
| İş etkisi | B'nin kendi verisi | A, B verisini okudu |

Üçüncü sütundaki sonuçların hiçbiri bu akıştan çıkmaz. Gerçekte test hesabı değişmiş olabilir. Bu yüzden yetkilendirme deneyinde negatif kontrolün kimliği, otomatik düzeltmeler dahil doğrulanır.

## Kuralı daraltma tasarımı

Jar eylemi bütün cookie'leri veya seçili isimleri güncelleyebilir; istisna listesi de tanımlanabilir. [Rule editor](https://portswigger.net/burp/documentation/desktop/settings/sessions/session-handling-rules#use-cookies-from-the-session-handling-cookie-jar). Hesap karşılaştırması için yalnız gereken cookie ve araç/URL kapsamını düşün. Çözüm her zaman “tüm oturum otomasyonunu kapat” değildir; test amacını bozan güncellemeyi görünür ve kontrollü kılmaktır.

Cookie domain/path eşleşmesi hesap izolasyonu sağlamaz; aynı uygulamadaki iki kullanıcı aynı cookie adını ve yolu kullanabilir. Ayrı çalışma bağlamı, açık rol etiketleri ve gönderilmiş isteği kontrol etme bu nedenle önemlidir. Bir response'da yeni Set-Cookie görülmesi de o değerin jar tarafından öğrenildiğini varsaymak için yeterli olmayabilir; ilgili aracın update seçimi incelenir.

## Kontroller ve teşhis

Pozitif kontrol: geçerli A oturumuyla A'ya ait nesne okunur. Negatif kontrol: A aynı state ve kuralla B nesnesinde reddedilir. Üçüncü kontrol: otomatik eylemin değiştirdiği header, Logger/tracer ile beklenen kimliğe ait kalır. Sadece HTTP 200 sayımı yerine dönen nesnenin sahipliği ve kimlik bağlamı kullanılır.

<details><summary>Alıştırmalar ve gerekçeli çözümler</summary>

1. Jar'da değer var, Repeater'da yok. Bu kesin hata mı? Kullanacak rule/macro veya doğru scope olmayabilir; depolama kullanımla eşit değildir.
2. A sekmesinden B verisi geldi, gönderilen cookie S_B oldu. IDOR kanıtı mı? Hayır, B kendi verisini okumuş olabilir; test kimliği değişmiştir.
3. İki hesap deney çizelgesi oluştur: taslak kullanıcı, kural sonrası cookie etiketi, beklenen nesne sahibi, gerçek yanıt. Bu dört alan sessiz hesap değişimini yakalar.

</details>

Mevcut kavram notu: Session Handling Rules Macros ve Kimlik Akışları (bu derleme dışında)

## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Sessions settings](https://portswigger.net/burp/documentation/desktop/settings/sessions)
- [Session handling rule editor](https://portswigger.net/burp/documentation/desktop/settings/sessions/session-handling-rules)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/sessions)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/sessions/session-handling-rules)
