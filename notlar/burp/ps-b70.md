---
id: ps-b70
title: Crawl paths görünümünde ilk yolu eylemi ve alt bulguyu ayırmak
tur: ders
seviye: orta
on_kosullar:
- B24
- B66
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/target/crawl-paths
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B24](ps-b24.md), [B66](ps-b66.md)

**Seviye:** orta  
**Edition:** Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Crawl paths görünümünde ilk yolu eylemi ve alt bulguyu ayırmak

## Hedef ve ön koşul

[B24 - Stateful crawl ile URL listesinden gezinme grafiğine geçmek](ps-b24.md) ve [B66 - Site map kaydının kaynağını ve istenmişlik durumunu izlemek](ps-b66.md) sonrasında crawl grafiğinin bir ekran görüntüsünü doğru kapsam ve zaman bağlamıyla oku. Stateful crawling'in genel mekanizması önceki derste açıklanmıştı; burada **Professional** Crawl paths arayüzünün gösterdiği ilk yol, HTTP mesajları ve issue simgelerinin anlamına odaklanıyoruz. Crawler veya browser çalıştırılmadı.

## Görünüm ilk keşfedilen yolu korur

First crawl path to location paneli bir konuma ilk bulunan yolu gösterir; sonradan daha kısa yol bulunsa da bunu en kısa yolla değiştirmez. Düzenli taramalar ortak görünümde, izole tarama ise kendi görevinin görünümünde incelenebilir. [Yol görünümü](https://portswigger.net/burp/documentation/desktop/tools/target/crawl-paths#viewing-crawl-paths).

Özgün grafikte başlangıç S, katalog K, ayrıntı D ve yardım H düğümleri olsun. İlk keşif S→K→D→H, daha sonra S→H olabilir. Ekrandaki uzun ilk yol, H'ye erişmenin tek veya zorunlu yöntemi değildir. Bu nedenle “bu sayfa ancak üç önceki adımdan sonra açılır” iddiası yalnız ilk yol görünümünden çıkarılamaz. Gerekli durum koşulları ayrıca sınanmalıdır.

## Eylem ile HTTP mesajı bire bir olmak zorunda değildir

Yol simgeleri tıklama, sayfa isteği, redirect, form, recorded login ve API işlemleri gibi eylemleri ayırır. HTTP messages paneli ilgili mesajları, Outlinks ise olası gezinme eylemleri ve tamamlananların ayrıntılarını gösterir. [HTTP](https://portswigger.net/burp/documentation/desktop/tools/target/crawl-paths#viewing-http-requests) ve [Outlinks](https://portswigger.net/burp/documentation/desktop/tools/target/crawl-paths#viewing-outlinks).

Kendi SPA modelimizde bir “ayrıntı” tıklaması önce veri isteği, sonra resim isteği oluştursun. Bir eylem iki mesaj ürettiği için tıklama sayısı ağ isteği sayısına eşit değildir. Başka bir tıklama yalnız tarayıcı içindeki görünümü değiştirebilir. Outlink'in listede bulunması ile crawler'ın onu tamamlamış olması da farklı bilgi düzeyleridir; tamamlanma zamanı ve mesajlar birlikte incelenir.

## Fragment gezinme hedefidir ama HTTP request-target parçası değildir

Belge destination URL'lerde fragment gösterildiğini belirtir. [URL ayrıntıları](https://portswigger.net/burp/documentation/desktop/tools/target/crawl-paths#viewing-http-requests). Bu arayüz bilgisiyle ham HTTP mesajını aynı metin sanmayız. Genel URL mekanizmasında `#` sonrası fragment sunucuya request-target içinde gönderilmez; tarayıcı/JavaScript bağlamında işlenebilir.

Özgün `https://egitim.invalid/panel#arsiv` örneğinde görünüm arşiv bölümünü ifade ederken ağ yolunun `/panel` olması çelişki değildir. Uygulama JavaScript'i fragment'i okuyup ayrıca API isteği üretebilir; bu yeni mesajın varlığı ayrı gözlemdir. Yalnız URL görünümünden sunucuya fragment içeriğinin gönderildiğini veya belirli endpoint'in çağrıldığını çıkaramayız. [PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md) temsil bileşenlerinin sınırını tamamlar.

## Üst düğümün simgesi alt öğeden gelebilir

Crawl ile audit birlikte yürütülmüşse issue bilgisi yol üzerinde gösterilebilir. Çocuk düğümleri olan bir düğüm en önemli alt issue'nun simgesini taşıyabilir. [Issue görünümü](https://portswigger.net/burp/documentation/desktop/tools/target/crawl-paths#viewing-issues). Üst düğümde renk görmek, zafiyetin üst sayfanın kendi isteğinde bulunduğu anlamına gelmez.

Kendi grafiğimizde K altında D ve H olsun; yalnız D'de bir Scanner sinyali bulunsun. K'nın simgesi, dalın altında dikkat gerektiren kayıt bulunduğunu özetleyebilir. Kanıtın hangi node, istek ve yanıta ait olduğunu seçmeden K endpoint'i için rapor yazmak yanlış konuma bulgu atfetmek olur. Issue ayrıntısı ve kaynak HTTP çiftine geri dönmek zorunlu ayrımdır.

## Yol kaydı yeniden üretme yardımcısıdır

Bir yol, bulguya erişirken izlenen eylemleri açıklayabilir; otomatik olarak minimal tekrar senaryosu veya bugün aynı durumda çalışan akış değildir. Oturum süresi, verinin varlığı ve tokenlar değişmiş olabilir. Kendi kontrol planımız yol sürümü, başlangıç kimliği, işlem etkileri, ilk varış zamanı ve ilgili ham mesajları kaydeder. Ekran görüntüsü yararlıdır ama bütün bu koşulları tek başına kapsamaz. Bu notun çizelgeleri gerçek scan çıktısı olarak etiketlenmez.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Ekran S→K→D→H gösteriyor. H için üç adım zorunlu mu? Hayır; bu ilk keşfedilen yol olabilir, en kısa veya zorunlu yol değildir.
2. K simgesi yüksek önem taşıyor, issue D'de. K'ya aynı bulgu atanabilir mi? Hayır; simge alt dalı özetleyebilir, ham kanıt D'ye aittir.
3. `panel#arsiv` için gezinme ve HTTP sütunları oluştur. Gezinmede fragment görünür; request-target `/panel` olur. JavaScript ek API mesajı üretiyorsa onu ayrı üçüncü gözlem olarak yaz.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Crawl paths](https://portswigger.net/burp/documentation/desktop/tools/target/crawl-paths)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/target/crawl-paths)
