---
id: ps-r2a6dbdc6e534
title: Görüntüden URL eylemine OCR ve tarayıcı arayüzü güven sınırı
tur: ders
seviye: ileri
on_kosullar:
- PF02
- PF05
- PF06
- PF10
kaynaklar:
- https://portswigger.net/research/safari-is-hot-linking-images-to-semi-random-websites
- https://support.apple.com/en-gb/guide/safari/ibrw20183ad7/26.0/mac/26
- https://portswigger.net/cms/images/76/df/bf6c-article-article.png
- https://portswigger.net/cms/images/8e/78/9738-article-showing-zon.com.gif
- https://portswigger.net/cms/images/09/d7/f5c9-article-javascript-url.png
- https://portswigger.net/cms/images/57/89/8027-article-showing-javascript-injection-from-image.gif
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF02](../temeller/ps-pf02.md), [PF05](../temeller/ps-pf05.md), [PF06](../temeller/ps-pf06.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** ileri  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Görüntüden URL eylemine OCR ve tarayıcı arayüzü güven sınırı

## Kaynak, katkı ve tarihsel sınır

Gareth Heyes’in 31 Ekim 2022 tarihli araştırması, sayfa sahibinin eklemediği bir bağlantının tarayıcı arayüzünde nasıl ortaya çıkabildiğini gösterir. Sayfanın DOM ağacında değişiklik aramak tek başına yeterli değildir: resimdeki yazı bir tarayıcı özelliği tarafından algılanıp gezinme eylemine dönüştürülebilir. Makale 3 Mayıs 2024’te güncellenmiştir; bu tarih bütün anlatılan davranışların yeniden denendiği veya hâlâ mevcut olduğu anlamına gelmez. [Araştırma](https://portswigger.net/research/safari-is-hot-linking-images-to-semi-random-websites)

Bu dersin özgün katkısı, **görüntü → tanınan metin → URL adayı → kullanıcıya gösterilen eylem → gezinme** zincirini ayrı güven kararları olarak ele almaktır. HTML gövdesi bütünüyle okundu; iki statik görsel doğrudan, iki animasyonun beşer karesi incelendi. Tarayıcı deneyi yapılmadı. Kaynakta gösterilen JavaScript sonucunun özel geliştirici ayarı gerektirdiği aşağıda korunur. Kullanıcı ilerlemesi ve Academy hesabı hakkında sonuç çıkarılmaz.

## DOM dışında bağlantı üretmek

Kaynağın başlangıç gözleminde bir marka logosu beklenmeyen bir alan adına yönelen Quick Look seçeneği üretir. Araştırmacı, geliştirici araçlarında sayfaya eklenmiş bir bağlantı bulamayınca resmi kontrollü metinle değiştirerek özelliğin OCR olduğunu ayırır. Logodaki görsel ayrıntı, tanınan metnin beklenen marka isminden farklı olmasına yol açar. Bu gözlem sunucunun ele geçirildiğini, sayfa JavaScript’inin değiştiğini veya görüntü biçiminde çalıştırılabilir kod bulunduğunu kanıtlamaz.

Apple’ın seçili Safari 26 rehberi, Live Text’in resimlerdeki sözcükleri ve web adreslerini tanıyabildiğini; metni seçme veya Control-tıklama sonrasında web sitesi açma ve Quick Look gibi işlemler sunabildiğini açıklıyor. Bu ürün belgesi **özelliğin varlığını** doğrular; 2022’deki hata zincirini doğrulamaz. [Apple Live Text rehberi](https://support.apple.com/en-gb/guide/safari/ibrw20183ad7/26.0/mac/26)

Bir yardım sayfasında `docs.example.test` yazan zararsız bir çizim düşün. Sayfa yazarı bunun yalnız görüntü olduğunu varsayabilir. Tarayıcı metni seçilebilir yapınca kullanıcının karşılaştığı davranış genişler. Burada iki ayrı sorumluluk vardır: içerik sahibinin resimde ne gösterdiği ve tarayıcının bu piksellerden hangi hedefi önerdiği. Birinci kaydın güvenilir olması ikinci dönüşümün doğru olduğu anlamına gelmez. Üstelik algılanan adresin sözdizimsel olarak geçerli olması, görselde amaçlanan adres olduğu anlamına da gelmez.

## Kullanıcı hareketini ve ağ sonucunu ayırmak

Kaynak, görüntü üzerine gelme ve menüden seçim yapma adımlarını anlatır. Bu nedenle “resim yüklenince her adrese otomatik istek gider” sonucu çıkarılamaz. Menüde hedef görünmesi, bağlantının açılması, bir isteğin gerçekten gönderilmesi ve hedefin yanıt vermesi farklı gözlemlerdir. Bir animasyonda son sayfanın görünmesi de menünün ilk açıldığı anda hangi ön isteklerin yapıldığını açıklamaz.

Özgün kayıt tasarımı şu sütunları ayrı tutar:

| Aşama | Saklanacak zararsız bilgi | Tek başına kanıtlamadığı |
|---|---|---|
| Görsel girdi | Resmin hash’i ve amaçlanan metin | OCR çıktısının doğruluğu |
| Tanınan metin | Gerçekten görülen karakterler | Gezinmeye izin verildiği |
| Menü eylemi | Görünen hedef ve gerekli kullanıcı hareketi | Ağ isteği gönderildiği |
| Sonuç | Gözlenen adres/bağlam ve hata durumu | Sayfa sahibinin yetkisiyle kod çalışması |

Bu tablo bir deney sonucu değildir; kaynak okumasından türetilen kanıt tasarımıdır. Tıklama ile oluşan bir gezinmeyi “etkileşimsiz” diye etiketlemek hem riski yanlış anlatır hem de düzeltmenin yanlış katmana uygulanmasına neden olur. Benzer şekilde tarayıcı arayüzü tarafından üretilen eylem ile sayfanın kendi bağlantısına ait eylem aynı olay kaydına sıkıştırılmamalıdır.

## Şema kontrolü ve tekrar yorumlama sınırı

Makaledeki ilk denemelerde HTTP ve HTTPS adresleri tanınırken başka şemaların doğrudan kullanımı başarısız olur. Sonraki tarihsel zincirde adresin gösterimi, başarısız gezinme ve yenileme farklı yorumlama adımlarıdır. Bu ders operasyonel dizeyi yeniden üretmez; önemli tasarım hatası, ilk aşamada izin verilen temsilin sonraki aşamada başka bir işlem olarak yorumlanabilmesidir.

Kaynağın son JavaScript gösterimi, geliştirici menüsündeki **Smart Search Field üzerinden JavaScript çalıştırmaya izin veren ayarın açık olmasına** bağlıdır. Araştırmada görülen bağlam `safari-resource` hata sayfasıdır. Bundan internetteki herhangi bir sitenin origin’inde kod çalıştığı, varsayılan Safari ayarlarında aynı sonuç alındığı veya bugünün Safari sürümünün etkilendiği çıkarılamaz. Bu turda bağımsız WebKit düzeltmesi/CVE kaydı doğrulanmadığı için bir düzeltme sürümü de atanmadı.

Savunma çıkarımı, izin kararını yalnız ilk metne bağlamamaktır. Eylem türü ve hedef, son tüketiciye verilen temsil üzerinden değerlendirilmelidir. Metnin sunum amacıyla kısaltılması veya yeniden biçimlendirilmesi, çalıştırılacak yeni komut üretmemelidir. Geliştirici özelliğinin açık olması ön koşulun parçasıdır; ürünün bütün kullanıcılarına ait varsayılan durum gibi genellenmez. Bu ilke mevcut AP09 temsil modelleriyle ilişkilidir, fakat AP09 testleri Safari’nin OCR, menü veya yenileme davranışını test etmez.

## Görsellerin gösterdiği ve göstermediği

RB10-01 kapakta logonun üzerine çıkan menü ve seçili metin görülür. RB10-02’nin 37 karesinden 0, 9, 18, 27 ve 36 incelendi: menü, bağlantı açma ve sonuç sayfası aşamaları vardır. Bu beş kare bütün animasyonun zamanlaması veya ağ izi değildir. RB10-03 tek satırlık tarihsel deney girdisidir; derse kopyalanmadı ve çalıştırılmadı.

RB10-04’ün 110 karesinden 0, 27, 54, 81 ve 109 incelendi. Seçili karelerde demo görüntüsü, menü, bağlantı hatası ve `safari-resource` bağlamındaki ileti görülür. Geliştirici ayarı ön koşulu metinden gelir; görüntü tek başına o ayarı kanıtlamaz. İki GIF kısmen okundu durumundadır. Görsellerdeki demo adresleri ziyaret edilmedi; hiçbir dış adrese deney isteği gönderilmedi.

## Yanlış pozitifler ve savunma kararı

OCR’ın yanlış sözcük çıkarması bir tanıma hatasıdır; güvenlik etkisini belirlemek için bunun hangi eyleme bağlandığı gerekir. Tanınan hedef doğru olsa bile kullanıcı arayüzü hedefi açık göstermiyorsa ayrı bir kullanılabilirlik/güven problemi olabilir. Tersine hedef açıkça gösterilip kullanıcı kendi seçimiyle gidiyorsa bu tek başına origin sınırının aşıldığını kanıtlamaz. “Her resim URL olabilir” ifadesi kaynağın çarpıcı çerçevesidir; her piksel dizisinin başarıyla adres olarak tanındığı nicel bir sonuç değildir.

Uygulama tarafında anlamlı bağlantının metin ve erişilebilir adla açık verilmesi, kullanıcıyı tarayıcının tahminine bağımlı bırakmayı azaltır. Tarayıcı tarafında son hedefin tutarlı gösterilmesi ve eylem/şema politikasının yeniden yorumlama boyunca korunması gerekir. Bunlar bu dersin tasarım çıkarımlarıdır; Safari’ye uygulanmış bir yama iddiası değildir. Görüntüyü yalnız HTML kaçışından geçirmek OCR zincirini ortadan kaldırmaz, çünkü burada girdi HTML ayrıştırıcısından sonra tekrar anlam kazanır.

## Alıştırmalar ve gerekçeli çözümler

1. **Tahmin:** DOM’da bağlantı yokken menüde bir URL görünüyor. “Sayfaya zararlı bağlantı enjekte edildi” sonucunun eksik adımını yaz.
2. **Karşı örnek:** Menü görülüyor fakat kullanıcı hiçbir seçenek seçmiyor. Hangi iki ağ/etki iddiası henüz kanıtlanmamıştır?
3. **Tasarım:** Yukarıdaki tabloya geliştirici ayarı, tarayıcı sürümü ve son işlem türü alanlarını ekle; bir ayar değiştiğinde hangi sonuçların yeniden ölçülmesi gerektiğini açıklayan dört cümlelik sözleşme yaz.

<details><summary>Çözümler ve nedenleri</summary>

1. DOM mutasyonu gösterilmemiştir. Tarayıcının görüntüden ürettiği yerel arayüz eylemi alternatif açıklamadır; önce bağlantının hangi bileşen tarafından oluşturulduğu belirlenmelidir.
2. Hedefe gezinme ve kod yürütme gösterilmemiştir. Ön izleme sırasında ağ isteği olup olmadığı da yalnız menü görüntüsünden bilinmez; “istek yoktur” biçimindeki ters iddia da kanıtsız kalır.
3. Sözleşme sürüm ve ayarları kayda bağlar; hedef önerisi, gezinme ve yürütme sonuçlarını ayrı tutar. Ayar kapatılınca özellikle izin verilen işlem türü yeniden değerlendirilir. OCR metninin aynı kalması yürütme sonucunun aynı kalacağı anlamına gelmez. Geçmiş kayıt korunur ve farklı ayar altında doğrulanmış gibi yeniden etiketlenmez.

</details>

## İlişkili öğrenme ve doğrulama sınırı

[PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) DOM ile tarayıcı tarafından sağlanan işlevleri ayırır; [PF06 - Origin Site SOP CORS CSP ve postMessage Güven Sınırları](../temeller/ps-pf06.md) origin sınırını kurar; [AP09 - Araştırmadan yerel modele hipotez düzeltme ve regresyon](../uygulamalar/ps-ap09.md) aynı girdinin farklı temsillerde farklı karar üretebilmesini öğretir. Bu ders yeni kod veya tarayıcı testi içermez. Kaynak temelli açıklama hazırlanması, araştırmadaki açığın tarafımızca yeniden üretildiği anlamına gelmez.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/research/safari-is-hot-linking-images-to-semi-random-websites)
- [support.apple.com](https://support.apple.com/en-gb/guide/safari/ibrw20183ad7/26.0/mac/26)
- [portswigger.net](https://portswigger.net/cms/images/76/df/bf6c-article-article.png)
- [portswigger.net](https://portswigger.net/cms/images/8e/78/9738-article-showing-zon.com.gif)
- [portswigger.net](https://portswigger.net/cms/images/09/d7/f5c9-article-javascript-url.png)
- [portswigger.net](https://portswigger.net/cms/images/57/89/8027-article-showing-javascript-injection-from-image.gif)
