---
id: ps-b73
title: WebSocket Repeater içinde mesaj yönünü ve durum sırasını korumak
tur: ders
seviye: orta
on_kosullar:
- B72
- PF11
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/repeater/websocket-messages
- https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/websockets/manipulating-websocket-messages
- https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/websockets
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge 2026-10-30; API referansı 2026.7; kurulu Burp doğrulanmadı
edition: Professional ve Community; özel kolonlar Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B72](ps-b72.md), [PF11](../temeller/ps-pf11.md)

**Seviye:** orta  
**Edition:** Professional ve Community; özel kolonlar Professional  
**Ürün sürümü:** Belge 2026-10-30; API referansı 2026.7; kurulu Burp doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# WebSocket Repeater içinde mesaj yönünü ve durum sırasını korumak

## Hedef ve ön koşul

[B72 - WebSocket handshake ile bağlantı ve uygulama kimliğini ayırmak](ps-b72.md) ve [PF11 - Eşzamanlılık Atomiklik ve İşlem Durumunu Modellemek](../temeller/ps-pf11.md) sonrasında aynı mesajı tekrar göndermenin neden yeni bir bağlantı kurmaktan farklı olduğunu ve history'deki sonraki olayın nasıl yorumlanacağını açıkla. Bu ders HTTP Repeater'daki tek istek/yanıt alışkanlığını WebSocket akışına koşulsuz taşımamayı öğretir. Professional ve Community belgeleri kullanıldı; bütün mesajlar sentetik modellerdir.

## Gönderilen yön alıcıyı değiştirir

WebSocket Repeater mesajı sunucuya veya istemciye göndermeyi seçebilir. İstemciye gönderme yalnız Burp Proxy üzerinden hâlâ açık bağlantılarda kullanılabilir. [Repeater sözleşmesi](https://portswigger.net/burp/documentation/desktop/tools/repeater/websocket-messages). İki yönün aynı byte dizisini taşıması aynı güven sınırının sınandığı anlamına gelmez.

Özgün çizim modelinde `renk=sari` mesajını sunucuya göndermek sunucunun iş kuralını; istemciye göndermek ise arayüzün aldığı veriyi nasıl işlediğini gözlemlemeye adaydır. İkinci yönde istemcinin ekranda sarı göstermesi, sunucunun renk değişikliğini kabul ettiğini kanıtlamaz. Görünen arayüz durumu, sunucuda saklanan durum ve ağ mesajı üç ayrı gözlemdir.

## Bağlantı geçmişi mesajın anlamına katılır

Bir sekme seçili bağlantı, mesaj editörü ve gönderilen/alınan olayların history'sini taşır. Bağlantıyı kapatma/yeniden bağlanma, açık başka bağlantıya attach olma veya yeni handshake kurma ayrı işlemlerdir. [Sekme öğeleri](https://portswigger.net/burp/documentation/desktop/tools/repeater/websocket-messages#websocket-repeater-tab).

Kendi durum makinemizde önce `odaya-katil`, sonra `renk-sec` mesajı geçerlidir. Aynı renk mesajını yeni bağlanmış, henüz odaya katılmamış bağlantıya göndermek önceki deneyin tekrarı değildir. Olumsuz sonuç format kontrolünden değil eksik durum geçişinden kaynaklanabilir. Bunun tersi olarak eski bağlantıda kalan oda seçimi, yeni kullanıcıyla sınandığı düşünülen mesajı yanlış nesneye yönlendirebilir.

## Sonraki gelen mesaj her zaman cevabın değildir

History'de otomatik olarak sonraki alınan mesajı seçme seçeneği vardır; bu kullanıcı arayüzü kolaylığı uygulama düzeyi nedensellik garantisi değildir. Kaynak iki yönlü asenkron akışa işaret eder. Kendi modelimizde renk isteğinden hemen sonra sunucu periyodik saat bildirimi göndersin. Saat mesajı bir sonraki olaydır ama renk isteğinin kabul mesajı değildir.

İyi fixture tasarımı mesaj türü, varsa işlem/correlation ID ve ilgili oda bilgisini kullanır. Bu alanlar uygulama sözleşmesinde yoksa yalnız sıradan kesin eşleme türetilmez. Birden fazla istemcinin olayları aynı bağlantı üzerinden yayınlanıyorsa zaman yakınlığı daha da zayıf ölçüttür. İlişki belirsizse kayıt “sonraki olay görüldü” düzeyinde kalır.

## Yeniden gönderme yinelenen etki doğurabilir

Belgedeki mesaj öğreticisi değiştirip yeniden gönderdikten sonra gönderim history'sini kontrol eder. [Mesaj iş akışı](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/websockets/manipulating-websocket-messages#steps). Gönderilmiş görünmek, uygulamanın işlemi idempotent yaptığı veya iki kez uygulamadığı sonucunu vermez.

Özgün modelde `renk=sari` bir değeri atarken `puan-ekle=1` birikimli olabilir. Aynı mesajı iki kez göndermenin sonuçları farklıdır. Geçerli bir yeniden üretme taslağı tekrarın beklenen etkisini önceden yazar; “aynı byte dizisi” ile “aynı iş durumu”nu eşitlemez. Bu notta tekrar mesajı gönderilmedi; yalnız anlamı modellenmiştir.

## Kayıtta üç sınırı birlikte tut

Bağlantı başlangıcı, uygulama durumu ve mesaj yönü kaydedilirse tek değişkenli karşılaştırma daha anlaşılır olur. Hata durumunda önce bağlantı açık mı, doğru sekmeye bağlı mı, gerekli durum kurulmuş mu ve beklenen alıcı seçilmiş mi soruları yanıtlanır. Bunlar açıklanmadan uygulama savunmasının geçtiği veya başarısız olduğu söylenmez. Repeater başka bağlama geçmişse eski history'nin tamamını yeni bağlamın kanıtı saymayız.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. İstemciye gönderilen mesaj arayüzü değiştirdi. Sunucu verisi de değişti mi? Bu gözlem onu göstermez; sunucu etkisi ayrı kanıt ister.
2. Renk mesajından sonra saat bildirimi geldi. Renk kabul edildi mi? Sıra yakınlığı yeterli değildir; mesaj türü ve korelasyon gerekir.
3. Katıl→renk seç akışını yeni ve eski bağlantı için çiz. Yeni bağlantıda katıl ön koşulu gerekir; eski bağlantının durumu kaydedilmelidir. Yalnız son mesajı kopyalamak bütün akışı kopyalamaz.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde resmî Burp gövdeleri okundu. JavaDoc/RFC kullanılmışsa yalnız belirtilen API/standart bölümleri incelendi. Örnekler özgün, açıklama amaçlı modellerdir; Burp, WebSocket bağlantısı, HTTP/2 isteği veya Java Bambda çalıştırılmadı. Kurulu ürün sürümü, lisans ve kullanıcı ilerlemesi bilinmiyor.

- [Working with WebSocket messages in Burp Repeater](https://portswigger.net/burp/documentation/desktop/tools/repeater/websocket-messages)
- [Manipulating WebSocket messages with Burp Suite](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/websockets/manipulating-websocket-messages)
- [Testing for WebSocket vulnerabilities with Burp Suite](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/websockets)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/repeater/websocket-messages)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/websockets/manipulating-websocket-messages)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/websockets)
