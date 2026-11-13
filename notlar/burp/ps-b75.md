---
id: ps-b75
title: WebSocket script filtresinde byte uzunluğu kimlik ve kolon sözleşmesi
tur: ders
seviye: orta
on_kosullar:
- B74
- E04
- PF02
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history/scripts
- https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history/custom-columns
- https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/core/ByteArray.html
- https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/proxy/ProxyWebSocketMessage.html
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge 2026-10-30; API referansı 2026.7; kurulu Burp doğrulanmadı
edition: Professional ve Community; özel kolonlar Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B74](ps-b74.md), [E04](../genisletme/ps-e04.md), [PF02](../temeller/ps-pf02.md)

**Seviye:** orta  
**Edition:** Professional ve Community; özel kolonlar Professional  
**Ürün sürümü:** Belge 2026-10-30; API referansı 2026.7; kurulu Burp doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# WebSocket script filtresinde byte uzunluğu kimlik ve kolon sözleşmesi

## Hedef ve ön koşul

[B74 - WebSockets history içinde yön kimlik ve filtreyle gözlem seçmek](ps-b74.md), [E04 - Bambda filtre ve kolonlarında bağlam boş değer ve maliyet](../genisletme/ps-e04.md) ve [PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md) sonrasında filtre sonucunun hangi veri türü üzerinde hesaplandığını açıkla. Genel Bambda yaşam döngüsünü tekrar etmek yerine WebSocket history bağlamındaki ölçüm birimi ve kolon anlamını inceliyoruz. Script filtre belgesi Professional ve Community'yi, custom column belgesi yalnız Professional'ı işaretliyor. Aşağıdaki tablo ve sonuçlar açıklama amaçlıdır; Java Bambda derlenmedi, Burp başlatılmadı.

## Filtre karar verir kolon bilgi gösterir

History script bağlamı `ProxyWebSocketMessage` ve `Utilities` sağlar. Filtre satırın gösterilmesine karar verir; custom column satıra hesaplanan bir hücre ekler. Ayar filtresi başlangıç script'ine dönüştürülebilir; Apply derleme/test, Apply & close uygulama adımıdır. Filtre mevcut ve sonraki kayıtlara uygulanır. [Script belgesi](https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history/scripts).

Özgün çalışma tablomuzda bir kolon `payload_bayt`, diğeri `yon`, üçüncüsü `baglanti` olsun. Büyük mesajı gizlemek ile büyüklüğünü görünür kılmak farklı inceleme tercihidir. Tüm büyük mesajları dışlayan görünüm, küçük mesajların tipik olduğuna ilişkin taraflı bir örneklem oluşturur. Önce bütün veri üzerindeki dağılımı anlamadan filtreyi kanıtın kendisi saymayız. Kolon başlığında yalnız “uzunluk” yazmak ölçüm birimini gizlediği için tekrar incelemeyi zorlaştırır.

## Length byte sayar karakter saymaz

Resmî filtre örneğinin açıklaması karakter derken kullanılan `message.payload().length()` API'de byte sayısını verir. `payload()` bir `ByteArray` döndürür. [ByteArray.length sözleşmesi](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/core/ByteArray.html#length()) bu ayrımı belirler. Kaynak açıklamasındaki sözcüğü API dönüş türüyle birlikte kontrol etmek gerekir.

Özgün, açıkça UTF-8 seçilmiş üç payload modeli:

| İçerik | Unicode kod noktası | UTF-8 byte | 300 byte üstü mü |
|---|---:|---:|---|
| 301 adet a | 301 | 301 | Evet |
| 200 adet ş | 200 | 400 | Evet |
| 300 adet a | 300 | 300 | Hayır |

Bu tabloda eşik kesin olarak büyüktür; eşitlik geçmez. Sonuç genel bir “300 harften uzun metin” sınıflandırıcısı değildir. Binary payload için metin karakteri saymak ayrıca anlamsız olabilir. Bu düşünce modelindeki UTF-8 seçimi Burp'un her `toString()` çağrısında UTF-8 kullandığı iddiası değildir. JavaDoc metinden byte üretirken Burp tarafından belirlenen encoding'e işaret eder; uygulama protokolünün encoding'i ayrı belirlenmelidir.

## Üç farklı kimliği tek sütuna sıkıştırma

API'de `id()` history mesajını, `webSocketId()` bağlantıyı tanımlar; `upgradeRequest()` kuruluş isteğine götürür. `editedPayload()` değişiklik yoksa null olabilir. [ProxyWebSocketMessage](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/proxy/ProxyWebSocketMessage.html). Bunların hiçbiri uygulamanın JSON içindeki `sid` alanıyla kendiliğinden aynı değildir.

Kendi sentetik örneğimizde bağlantı 8 üzerinde mesaj 41 ve 42 aynı uygulama oturum etiketi `demo-A` taşısın. Mesaj numarasıyla gruplamak iki kayıt verir; bağlantıyla gruplamak bir konuşma verir. Oturum etiketi boş gelen üçüncü mesajı yeni bağlantı diye saymak hatalıdır. Etiketin anlamı uygulama şemasından gelir. Gizli gerçek tokenları hücreye dökmek yerine bu dersteki gibi sentetik etiket veya gerekli en küçük temsil tercih edilir.

## Kolonun boş değeri belirsizliği gizlemesin

Custom column script'i hücrede gösterilecek veriyi üretir; başlık ve library kaydı ayrı seçimlerdir. [Kolon belgesi](https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history/custom-columns). Kendi tasarımımızda `sid` alanının bulunmaması, boş string olması, yanlış tür taşıması ve mesajın JSON olmaması dört farklı sonuçtur. Hepsini boş hücreye çevirmek gözlemi sadeleştirir fakat hata nedenini kaybettirir.

Gerçek JSON alanını tanımak için açgözlü bir metin eşleşmesine güvenmek yerine belirlenmiş şemayı ayrıştırmak gerekir. Örneğin başka alanlardaki tırnaklar, escape edilmiş karakterler veya iç içe nesneler basit kesme işleminin yanlış metni seçmesine neden olabilir. Bu not bir parser uygulaması sunmuyor; kolonun beklenen davranış tablosunu kuruyor. “Yok”, “boş”, “tür hatası” ve “geçersiz biçim” durumlarını ayıran sentetik fixture'lar bu sözleşmeyi sınamak için başlangıçtır.

## Küçük fixture ile maliyet ve doğruluk düşünmek

Kaynak, ağır script'lerin Burp'u yavaşlatabileceğini belirtir. Kendi kontrol planımız normal kısa mesaj, çok büyük mesaj, binary içerik, editedPayload null ve bozuk JSON durumlarını kapsar. Her satırda aynı pahalı işlemi tekrarlamak tablo yenilenince büyüyen maliyet yaratabilir. Bir kez derlenmiş olmak bütün veri kümesinde doğru ve hızlı çalıştığını göstermez; buna ilişkin çalışma ölçümü burada yapılmadı.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. UTF-8 olarak 200 ş taşıyan gelen mesaj, 300 byte üstü filtreden geçer mi? Evet, 400 byte taşır. 200 kod noktası olması byte karşılaştırmasını değiştirmez; yalnız uzunluk koşulu incelenmiştir.
2. Aynı bağlantıdaki iki mesaj farklı id döndürüyor. Yeni kullanıcı mı var? Bu sonuç çıkmaz; history mesaj kimliği bağlantı ve kullanıcı kimliğinden ayrıdır.
3. Bir sid kolonu için dört satırlı fixture tablosu tasarla. Alan yok→yok; boş string→boş; sayı→şema tür hatası; bozuk JSON→ayrıştırma hatası. Bunları tek boş hücrede birleştirmemek incelemenin nedenini korur. Burp'ta çalıştırılmış çözüm değildir.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde resmî Burp gövdeleri okundu. JavaDoc/RFC kullanılmışsa yalnız belirtilen API/standart bölümleri incelendi. Örnekler özgün, açıklama amaçlı modellerdir; Burp, WebSocket bağlantısı, HTTP/2 isteği veya Java Bambda çalıştırılmadı. Kurulu ürün sürümü, lisans ve kullanıcı ilerlemesi bilinmiyor.

- [Filtering the WebSockets history with scripts](https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history/scripts)
- [Adding custom columns in the WebSockets history](https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history/custom-columns)
- [Montoya 2026.7 ByteArray — length](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/core/ByteArray.html)
- [Montoya 2026.7 ProxyWebSocketMessage — payload ve kimlikler](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/proxy/ProxyWebSocketMessage.html)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history/scripts)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history/custom-columns)
- [portswigger.github.io](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/core/ByteArray.html)
- [portswigger.github.io](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/proxy/ProxyWebSocketMessage.html)
