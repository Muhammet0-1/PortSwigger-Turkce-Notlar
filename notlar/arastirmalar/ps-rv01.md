---
id: ps-rv01
title: Sürüm Kanalı Paket Runtimeı ve Yapılandırma Davranışını Ayırmak
tur: ders
seviye: orta
on_kosullar:
- B01
- B06
- B72
kaynaklar:
- https://portswigger.net/burp/releases/dast-2026-10-2
- https://portswigger.net/burp/releases/professional-community-2026-10-1
- https://portswigger.net/burp/releases/professional-community-2026-9-3
- https://portswigger.net/burp/releases/professional-community-2026-10
- https://portswigger.net/burp/releases/professional-community-2026-9-2
- https://portswigger.net/burp/releases/professional-community-2026-9-1
- https://portswigger.net/burp/releases/professional-community-2026-9
- https://portswigger.net/burp/releases/professional-community-2026-8
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Kaynak sürümleri Desktop 2026.8–2026.10.1; DAST 2026.10.2 runtime karşılaştırması
edition: Desktop Professional/Community; özellik editionı ayrıca değerlendirilir
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B01](../burp/ps-b01.md), [B06](../burp/ps-b06.md), [B72](../burp/ps-b72.md)

**Seviye:** orta  
**Edition:** Desktop Professional/Community; özellik editionı ayrıca değerlendirilir  
**Ürün sürümü:** Kaynak sürümleri Desktop 2026.8–2026.10.1; DAST 2026.10.2 runtime karşılaştırması  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Sürüm Kanalı Paket Runtimeı ve Yapılandırma Davranışını Ayırmak

## Amaç ve önceki bilgi

Bir sürüm numarasını tek başına yetenek listesi olarak kullanma. Ürün ailesi, dağıtım kanalı, paket içeriği ve yerel yapılandırma ayrı değişkenlerdir. Temel kullanım için [Ürün edition ve çalışma bağlamını seçmek](../burp/ps-b01.md) ve [Repeater ile tek değişkenli istek deneyi](../burp/ps-b06.md) yeterlidir; burada aynı arayüzün nasıl kullanılacağı yerine sürüm değişiminin bir karşılaştırmayı nasıl etkileyebileceği ele alınır.

Özgün örnekte iki öğrenci aynı sentetik kitaplık isteğini incelesin. Biri Stable, diğeri Early Adopter paketini kullanıyor; işletim sistemleri de farklı. Çıktılar ayrıştığında yalnız URL'yi eşitlemek deney koşullarını eşitlemez. Kayda ürün, kanal, tam sürüm, platform, profil ve test edilen davranış yazılır. Sayısal olarak büyük görünen sürüm her zaman aynı kanaldaki daha yeni öneri anlamına gelmez.

## Kanal ve tekrar tablosu

| Resmî kayıt | Kanal | Bu karşılaştırmadaki rol |
|---|---|---|
| [Desktop 2026.9](https://portswigger.net/burp/releases/professional-community-2026-9) | Early Adopter | Eylül özellik grubunun ilk bu partideki kaydı |
| [Desktop 2026.9.1](https://portswigger.net/burp/releases/professional-community-2026-9-1) | Stable | Büyük ölçüde aynı grup; ayrıca OpenAPI dış referans güvenliği düzeltmesi bildiriliyor |
| [Desktop 2026.10](https://portswigger.net/burp/releases/professional-community-2026-10) | Early Adopter | Digest desteğinin dönüşü ve bir dizi yapılandırma/işlem düzeltmesi |
| [Desktop 2026.10.1](https://portswigger.net/burp/releases/professional-community-2026-10-1) | Stable | Ekim grubuna ek olarak genişletilmiş AT bağlam aktarımı ve browser düzeltmesi |
| [Desktop 2026.9.3](https://portswigger.net/burp/releases/professional-community-2026-9-3) | Stable | Aynı gün AT aktarımı/browser değişimlerinin başka sürüm kaydı |

Bu bir yükseltme grafiği veya bütün patchlerin eşitliği iddiası değildir. 9.3 sayfasında yazmayan her 10.1 düzeltmesini 9.3'e taşımak hatadır. Aynı cümlenin iki sürümde bulunması iki bağımsız mekanizma dersi gerektirmez; kaynak tarihleri ve kapsam farkı korunur. Bir satırın yokluğu da özelliğin kesin bulunmadığına tek başına kanıt olmaz.

## Paket runtimeı ile uygulama hedefini ayır

[2026.9.2](https://portswigger.net/burp/releases/professional-community-2026-9-2) yalnız browser güncellemesi bildirir: Windows/macOS için Chromium 154.0.8037.98, Linux için 154.0.8037.97. Aynı browser değerleri 2026.10 kaydında da vardır. 2026.9.3/10.1 bunları sırasıyla 156.0.8078.48 ve 156.0.8078.47 olarak listeler. Bunlar kaynak paketin değerleridir; bu bilgisayarda o browserın bulunduğu sonucu çıkarılmaz.

[Desktop 2026.8](https://portswigger.net/burp/releases/professional-community-2026-8) paket Java runtimeını OpenJDK 26.0.2 olarak belirtir. DAST 2026.10.2 ise farklı ürün için Java 21.0.13 ve Zulu 21.54.107 bildirir. Java extensionın derleme hedefi, Burp paket runtimeı ve tarayıcı motoru üç ayrı sürüm sütunudur. [Montoya başlangıcı Java hedefi ve extension yaşam döngüsü](../genisletme/ps-e03.md) ve [Pasif Metin Atölyesi Montoya Extension Uygulaması](../uygulamalar/ps-ap07.md) derslerindeki yerel derleme kanıtı, bu release paketlerinin kurulduğu kanıt değildir.

Özgün kayıt taslağında `ürün=Desktop`, `kanal=Stable`, `paket=bildirilen`, `browser=ölçülmedi`, `extension hedefi=yerel kayıt` alanlarını ayrı tut. Kaynakta bildirilen sürümü ölçülen sürüm alanına kopyalarsan sonraki teşhis yanlış başlangıç noktasına bağlanır. Browser güncellemesini yalnız görsel tema değişikliği sayma; fakat release metninde olmayan ağ davranışı veya güvenlik düzeltmesini de tahmin etme.

## Yapılandırma korunması bir davranış sözleşmesidir

Ekim kayıtları, `--config-file` yüklerken SOCKS bypass listesinin kaybolabilmesini ve streaming Repeater yanıtının iptal edilememesini düzelttiklerini açıklar. Bozuk proje onarımında WebSocket bağlantı verisinin korunması ile extensionlar tam yüklenmeden güncellemede ayarların korunması da bu gruptadır. Bunları sadece “küçük hata düzeltmesi” başlığı altında kaybetmek, bir eski gözlemin hangi koşuldan etkilendiğini unutmaya neden olur.

Özgün negatif kontrol taslağı: yapılandırmada ayrı tutulan iki sentetik yol için beklenen ağ rotasını önceden yaz. Birinin proxyden geçmesi, diğerinin bypass olması gerekiyorsa yalnız UI listesinin görünmesi yeterli gözlem değildir. Gelecekte yetkili yerel uygulamada gerçek rota kanıtı ayrıca alınır. Bu görev böyle bir deney çalıştırmadı ve hiçbir dış proxyye bağlanmadı.

Streaming iptalinde de “iptal düğmesine basıldı”, “istemci okumayı kesti” ve “sunucu işi durdu” ayrı sonuçlardır. Release istemci tarafındaki düzeltmeyi bildirir; uygulama sunucusunda rollback garantisi vermez. WebSocket sekmesinin kurtarılması aynı eski oturumun hâlâ yetkili olduğu sonucunu da taşımaz. [WebSocket handshake ile bağlantı ve uygulama kimliğini ayırmak](../burp/ps-b72.md) bağlantı ile kimlik ayrımını açıklar.

## Ortam hatası ile uygulama hatasını ayır

Eylül Stable kaydı AppLocker/WDAC altında native kitaplık yükleme yerinin düzeltilmesini ve Montoya ByteArray aralık aramasındaki geçerli aralık exceptionının giderilmesini bildirir. Böyle bir eski hata, uygulama verisinin mutlaka bozuk olduğu anlamına gelmeyebilir. Önce hangi katmanın exception ürettiğini ayır: araç başlatma, extension çağrısı, HTTP taşıma veya uygulama cevabı.

Özgün karar çizelgesinde en küçük yeniden üretim, beklenen aralık/sınır ve paket bilgisi bir satırda bulunur. Sürüm notuyla benzerlik yalnız olası açıklamadır; kurulu paketi ölçmeden “bu bug düzeldi” veya “aynı bug geri geldi” denmez. Güncelleme kararı da bu nottan otomatik yapılmaz.

## Alıştırmalar

> **Question:** 1. 9.3 ve 10.1 aynı tarihte; bütün davranışları eşit mi?
> Hayır. Kaynakta ortak duyurular var, fakat farklı bug listeleri bulunuyor. Kanıtı yalnız ilgili paragrafın kapsamına bağla.

> **Question:** 2. Release Java 26 diyor; AP07 Java hedefini değiştirmeli miyiz?
> Bu sonuç çıkmaz. Paket runtimeı ile extension hedefi ayrıdır; mevcut derleme sözleşmesi ve uyumluluk ayrı incelenir. Bu ders mevcut kodu değiştirmez.

> **Question:** 3. Streaming iptalinden sonra sipariş oluşmuş; release başarısız mı?
> Yalnız bu bilgiden söylenemez. İstemci iptali ile sunucudaki işlem durumu farklı sözleşmelerdir; sunucu sonucu ayrı kanıt ister.

## Doğrulama ve devam sınırı

Bu ders kamu sürüm gövdelerinin 30 Ekim 2026 okumasına dayanır. Kurulum, güncelleme, Burp/DAST çalıştırma veya canlı hedef testi yapılmadı. Temsilî tablolar özgün değerlendirme taslaklarıdır; gözlenen ürün çıktısı değildir. Kurulu sürüm, lisans ve kullanıcı ilerlemesi bilinmiyor. Sürüm sayfasındaki indirme/lisans arayüzünün anonim mesajı kullanıcının lisans durumu sayılmaz. Bağlı Chromium belgeleri ve release dışı şemalar bu okumanın tamamıymış gibi işaretlenmedi.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-10-2)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-10-1)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-9-3)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-10)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-9-2)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-9-1)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-9)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-8)
