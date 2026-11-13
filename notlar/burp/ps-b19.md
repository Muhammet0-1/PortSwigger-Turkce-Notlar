---
id: ps-b19
title: Session rule sırası araç URL ve parametre kapsamı
tur: ders
seviye: orta
on_kosullar:
- B18
- PF03
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/settings/sessions/session-handling-rules
- https://portswigger.net/burp/documentation/desktop/settings/sessions
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Community / Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B18](ps-b18.md), [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Community / Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Session rule sırası araç URL ve parametre kapsamı

## Hedef ve ön koşullar

[B18 - Cookie jar ile hesap ve oturum bağlamını korumak](ps-b18.md) üzerinden isteğe uygulanacak eylemleri bir dönüşüm zinciri olarak düşün. Session rule, hedef izninin yerine geçen scope belgesi değildir; seçili araç/URL/parametre için mesaj üzerinde işlem yapar. Community/Professional kaynakları kullanılmış, gerçek rule eklenmemiştir.

## Kuralın iki yarısı

Scope, eylemin nerede uygulanacağını; Details içindeki actions ne yapılacağını belirtir. Eylemler sırayla yürür, bazıları devamı durdurur. Cookie/parametre/header değiştirme, session doğrulama, macro ve extension eylemleri farklı etkilerdir. [Session rule editor](https://portswigger.net/burp/documentation/desktop/settings/sessions/session-handling-rules).

Özgün sentetik zincir: R1 jar'dan session ekliyor, R2 yalnız `/training/save` için csrf yeniliyor, R3 `X-Lab-Role: learner` ekliyor. Her adımdan sonra beklenen isteği yazmak, son mesajdaki farkı hangi eylemin ürettiğini açıklamayı sağlar. “Aynı URL” yeterli değildir; tool kapsamı Repeater'ı dışlıyorsa orada kural çalışmaz.

## Scope alanlarının anlamını dar tut

Tool kapsamı hangi Burp aracının isteğine bakılacağını; URL kapsamı all/suite/custom seçimini; parameter kapsamı belirli isimlerin bulunduğu istekleri seçmeyi sağlar. Ama **Replace matching part of the request** bütün istek üzerinde çalışır ve parameter scope'u dikkate almaz. Bu istisna, regex ile JSON veya karmaşık gövde düzeltmesinde önemlidir.

Kurgusal yanlış ayar: kullanıcı `csrf` parametresini sınırladığını sanıp bütün request'te `user` dizgesini `admin` yapan genel replacement ekliyor. Header, path veya JSON metni de etkilenebilir. Bu durum uygulamanın “admin” ürettiği gözlemi olarak kaydedilemez; test aracı mesajı değiştirmiştir. Dar literal alan ve kontrollü eşleştirme, eylem sınırına uygun seçilmelidir.

## Scanner davranışını genelleme

Crawl ve crawl-driven audit oturumlarını Scanner kendisi yönetir; session rules genel olarak bu isteklerde uygulanmaz, yalnız **Set a specific cookie or parameter value** ve/veya **Invoke a Burp extension** eylemlerinden oluşan kurallar istisnadır. Ayrıca Intruder/Scanner doğrudan kuralın güncelleyeceği parametreyi test ederken payload'ın ezilmesini önleyen davranış vardır. [Sessions etkileşimi](https://portswigger.net/burp/documentation/desktop/settings/sessions#session-handling-rules).

Bu nedenle Repeater'da başarılı oturum yenilemesi, aynı kuralın her Scanner aşamasında aynı biçimde çalıştığını kanıtlamaz. Testin aracı, scan türü ve değiştirilen alan kaydedilmelidir. Edition etiketi de otomatik Scanner'ın Community'de bulunduğu anlamına gelmez.

## Kontrol matrisi

| Girdi | Beklenti | Kontrol amacı |
|---|---|---|
| Repeater, `/training/save`, csrf var | Seçili yenileme uygulanır | Pozitif scope |
| Repeater, `/training/read`, csrf yok | Yenileme uygulanmaz | URL/parametre negatif |
| Başka araç, aynı save isteği | Tool kapsamına göre uygulanmaz | Araç negatif |
| Csrf alanını özellikle test eden payload | Güncelleme davranışı ayrıca incelenir | Payload'ın korunması |

Bunlar tasarım beklentisidir; Burp'te uygulanmış sonuç değildir. Gerçek doğrulamada tracer eylem sırası ve gönderilen mesaj birlikte incelenir.

<details><summary>Alıştırmalar ve çözümler</summary>

1. Repeater'da kural yok, Scanner'da var. İlk kontrol? Tool scope ve scanner'ın oturum yönetim aşaması.
2. Parameter scope bir regex replacement'ı sadece o parametreye bağlar mı? Belgedeki istisna nedeniyle hayır.
3. R1/R2 sırasını ters çeviren bir karşıörnek tasarla. Önce eski oturumla token alıp sonra başka oturum cookie'si eklenirse token-session bağı kopabilir; sıra semantiği önemlidir.

</details>


## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Session handling rule editor](https://portswigger.net/burp/documentation/desktop/settings/sessions/session-handling-rules)
- [Sessions settings](https://portswigger.net/burp/documentation/desktop/settings/sessions)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/sessions/session-handling-rules)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/sessions)
