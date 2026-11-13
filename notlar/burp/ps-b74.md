---
id: ps-b74
title: WebSockets history içinde yön kimlik ve filtreyle gözlem seçmek
tur: ders
seviye: orta
on_kosullar:
- B72
- B64
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history
- https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history/filter-settings
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge 2026-10-30; API referansı 2026.7; kurulu Burp doğrulanmadı
edition: Professional ve Community; özel kolonlar Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B72](ps-b72.md), [B64](ps-b64.md)

**Seviye:** orta  
**Edition:** Professional ve Community; özel kolonlar Professional  
**Ürün sürümü:** Belge 2026-10-30; API referansı 2026.7; kurulu Burp doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# WebSockets history içinde yön kimlik ve filtreyle gözlem seçmek

## Hedef ve ön koşul

[B72 - WebSocket handshake ile bağlantı ve uygulama kimliğini ayırmak](ps-b72.md) ve [B64 - Intruder capture ve view filtrelerinde gözlem kaybını yönetmek](ps-b64.md) sonrasında WebSocket history'de bir kaydı bağlantı, yön ve düzenleme geçmişiyle tanımla. Intruder'daki capture/view ayrımı önceki derste işlenmişti; burada Proxy'nin WebSocket görünüm ve arama davranışına odaklanıyoruz. Genel history ve filtre iki masaüstü edition'da, custom column Professional koşuluyla ele alınır. Browser veya Proxy başlatılmadı.

## Intercept kapalı olmak history kapalı demek değildir

WebSockets history Intercept kapalıyken de güncellenir. Kayıtlar yön, zaman, TLS, listener, düzenlenmişlik ve Burp iç WebSocket ID gibi bilgiler taşır. [History](https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history). Mesajı duraklatmamakla mesajı hiç gözlemlememek farklı davranışlardır.

Özgün fixture'ımızda C1 bağlantısının iki dışa, bir içe mesajı; C2'nin bir içe mesajı bulunsun. Sadece URL ve zaman sütunuyla sıralamak olayları birbirine karıştırabilir. Her satırda bağlantı C1/C2 ve yön birlikte tutulduğunda hangi konuşmanın parçası olduğu açıklanır. İç araç ID'sini kullanıcı hesabı veya uygulama tokenı diye kullanmayız.

## Düzenlenmiş mesajın kökeni kayda girer

Seçili öğenin mesajı alt panelde görülür; değiştirilmiş sürümler ayrı gösterilebilir. Değişiklik kullanıcı interception'ı, otomatik değişim veya match/replace kuralından gelebilir. [Mesaj görünümü](https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history#viewing-a-request). Bu nedenle “server bu değeri yolladı” iddiasından önce hangi sürümün incelendiği bilinmelidir.

Kendi örneğimizde gelen `renk=mavi` bir yerel kural nedeniyle istemciye `renk=sari` olarak iletilmiş olsun. Arayüz sarı gösteriyorsa bu, sunucunun sarı gönderdiğinin kanıtı değildir. Özgün ve değiştirilmiş değer, kural adı ve yön ayrı kaydedilirse gözlem yeri anlaşılır. Tek ekran görüntüsü değişiklik zincirini göstermiyorsa yorumun sınırı açık kalır.

## Display filtresi veri silmez

Filtre scope, yön, arama ifadesi, annotation ve listener gibi ölçütlerle görünümü seçer. Gizlenen öğeler silinmez; Filter on/off mevcut seçimleri sıfırlamadan filtreyi ve arama çubuğunu açıp kapatabilir. [Filtre ayarları](https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history/filter-settings). Başka bir listener'dan gelen olayın görünmemesi mesajın hiç oluşmadığı anlamına gelmez.

Sentetik dört satırın yalnız C1'den sunucuya giden ikisini gösteriyorsak sunucudan hiç mesaj gelmediği sonucunu çıkaramayız. Görünüm ters yöne kapalıdır. Listener filtresi de hesap rolünü otomatik kanıtlamaz; iki browser bağlamını ayrı listener'larla düzenlemek ancak gerçekten o bağlamlar doğru eşlendiğinde anlam kazanır. Filtre etiketini kullanıcının kimliği yerine koymayız.

## Arama kapsamı görünür tablodan geniştir

History araması bütün sütunların temel verisi üzerinde çalışır; uygulanan görünüm filtresinden bağımsızdır. [History yönetimi](https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history#managing-the-websockets-history). Bu, arama sonucunun yalnız ekrandaki satırlarla sınırlandığını varsayan kişinin şaşırabileceği bir davranıştır.

Kendi modelimizde görünüm yalnız outgoing, aranan etiket ise incoming mesajda olsun. Arama ve görünüm farklı seçim aşamalarıdır; bütün veriyi gösteren kontrol penceresi hangi öğenin neden gizlendiğini anlamaya yardım eder. Yeni history penceresine farklı display filter konabilir; bunu bağımsız yeni trafik kaydı sanmayız. Filtre/arama tanımıyla birlikte seçili bağlantıyı yazmak, tekrar incelemeyi kolaylaştırır.

## Kanıt defterinin en küçük satırı

Bir öğretim kaydında bağlantı referansı, mesaj ID, yön, ham/edited seçimi, tarih ve uygulama korelasyon alanı yeterli bir başlangıçtır. Gereksiz oturum verisi paylaşılmaz; gerçek içerik yerine sentetik değerlerle aynı ilişki kurulabilir. “History satırı var” mesajın o gözlem noktasında bulunduğunu anlatır. İşlem sonucu, doğru kullanıcı ve yetkili nesne hâlâ ayrı sorulardır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Intercept off. History boş olmak zorunda mı? Hayır; durdurma ile kayıt görünümü ayrı davranışlardır.
2. Yalnız outgoing filtreli görünümde yanıt yok. Sunucu sustu mu? Çıkarılamaz; incoming öğeler gizlenmiş olabilir.
3. `mavi→sari` yerel değişimini üç sütunla kaydet. Özgün gelen, değişim kuralı ve istemciye giden değer ayrı tutulur; sunucuya son değeri yanlış atfetme.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde resmî Burp gövdeleri okundu. JavaDoc/RFC kullanılmışsa yalnız belirtilen API/standart bölümleri incelendi. Örnekler özgün, açıklama amaçlı modellerdir; Burp, WebSocket bağlantısı, HTTP/2 isteği veya Java Bambda çalıştırılmadı. Kurulu ürün sürümü, lisans ve kullanıcı ilerlemesi bilinmiyor.

- [WebSockets history](https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history)
- [Filtering the WebSockets history](https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history/filter-settings)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/proxy/websockets-history/filter-settings)
