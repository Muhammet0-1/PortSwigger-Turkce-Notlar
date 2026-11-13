---
id: ps-b41
title: DOM Invader web messages içinde origin source ve sentetik replay
tur: ders
seviye: orta
on_kosullar:
- B40
- PF06
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/dom-invader/web-messages
- https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/web-messages
- https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/main
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community Edition
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B40](ps-b40.md), [PF06](../temeller/ps-pf06.md)

**Seviye:** orta  
**Edition:** Professional ve Community Edition  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DOM Invader web messages içinde origin source ve sentetik replay

## Hedef ve ön koşul

[B40 - DOM Invader canary akışında kaynak bağlam ve yürütme koşulu](ps-b40.md) ve [PF06 - Origin Site SOP CORS CSP ve postMessage Güven Sınırları](../temeller/ps-pf06.md) sonrasında web message gövdesi, gönderen origin'i ve window referansını ayrı değerlendir. DOM Invader Messages görünümü HTTP history değildir; browser içindeki `postMessage` olaylarını izler. Burada message gönderilmedi veya replay yapılmadı.

## Loglama seçeneği otomatik mesaj da üretebilir

Postmessage interception varsayılan kapalıdır. Açıldığında kayıtla birlikte varsayılan otomatik mesaj üretme ve değiştirme özellikleri devreye girebilir. [Web message akışı](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/web-messages#identifying-interesting-web-messages). Bu nedenle interception kelimesini salt pasif dinleme olarak yorumlamayız; ilgili alt ayarlar kontrol edilir.

Özgün modelimiz bir iframe'den `renk=mavi` bildirimi alan eğitim ekranıdır. Ekranın normal akışında iki mesaj varken araç beş sentetik deneme eklediyse yedi satırın tamamını “uygulama kendiliğinden gönderdi” diye raporlamak yanlıştır. Kayıtta normal mesaj, değiştirilmiş veri ve araç üretimi ayrı işaretlenir. Araç üretimi satırlar için sayısal ID bulunmayabilir. [Mesaj ayarları](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/web-messages#generate-automated-messages).

## Bir özelliğin okunması doğrulandığı anlamına gelmez

Origin, data ve source alanlarının kod tarafından okunması inceleme ipucudur; origin veya source'a erişilmiş olması doğru doğrulama yapıldığının ispatı değildir. [Mesaj ayrıntıları](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/web-messages#message-details). Kod origin'i yalnız loglamak için okuyabilir, sonra gelen veriyi koşulsuz kullanabilir.

Ters yönde, origin okunmadı diye her durumda aynı açık sonucu çıkarılmaz: hangi window'un kabul edildiği, veri şeması ve son kullanım yolu da incelenir. Güvenli tasarımda beklenen origin, uygun gönderici referansı, mesaj türü ve veri şeması iş akışının gerektirdiği şekilde doğrulanır. Bunlardan yalnız bir kutunun işaretli olması genel güvence değildir.

## Araçtaki origin değişimi tarayıcı yeteneği değildir

DOM Invader origin spoofing ile hatalı başlangıç/son eşleşmelerini araştırabilir. Bu kontrollü instrumentation sonucunu, normal JavaScript'in gerçek `postMessage` olayına istediği origin'i atayabildiği şeklinde anlatmayız. Normal olayın origin'i gönderici bağlamından gelir; araç içi sentetik replay başka bir koşuldur. [Spoof ayarı](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/web-messages#postmessage-origin-spoofing).

Özgün örnekte alıcı `https://panel.egitim.invalid` beklesin. Metin içinde `panel.egitim.invalid` geçmesini yeterli sayan bir kontrol ile exact origin eşitliği aynı değildir. Ancak bir sentetik değer kontrolü geçse bile gerçek tarayıcıda denetlenebilir gönderici bağlamı, pencere ilişkisi ve olayın veri yoluna ulaşması ayrıca gösterilmelidir. Bu ders gerçek origin veya hedef kurmuyor.

## Sinyalden kanıta geçerken zaman ve kimliği koru

Duplicate filter aynı değerli mesajları gruplayabilir; tek satır tek olay anlamına gelmez. Cross-domain leak sinyali ise URL'den başka origin'e veri taşınmasını işaret eder; bu verinin hassaslığı ve alıcının güven sınırı ayrı incelenir. Build PoC ile HTML oluşturulması da başarılı gerçek etkiyle eşdeğer değildir. Önce hangi mesajın, hangi bağlamda, hangi veriyle işlevi etkilediği kaydedilir.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Origin accessed=true, doğrulama güvenli mi? Bilinmiyor; alanın nasıl kullanıldığı okunmalı.
2. Spoof replay başarı gösterdi. Normal sayfa origin'i serbestçe seçebilir mi? Hayır; araç içi değiştirilmiş olayla gerçek gönderici bağlamı ayrılır.
3. Yedi satırlı örneğe köken ve özgün/değiştirilmiş veri sütunları ekle. İki doğal, beş sentetik olay ayrılınca uygulama davranışına atfedilebilen kanıt netleşir.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Testing for DOM XSS using web messages](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/web-messages)
- [Web message settings](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/web-messages)
- [Main DOM Invader settings](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/main)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/web-messages)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/web-messages)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/main)
