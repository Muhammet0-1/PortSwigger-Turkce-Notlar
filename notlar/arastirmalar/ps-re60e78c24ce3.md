---
id: ps-re60e78c24ce3
title: Cache kurallarında ayırıcı normalizasyon ve yanlış paylaşım
tur: ders
seviye: ileri
on_kosullar:
- PF01
- PF02
- PF03
- PF04
- PF10
kaynaklar:
- https://portswigger.net/research/gotta-cache-em-all
- https://www.rfc-editor.org/rfc/rfc9111.html
- https://www.rfc-editor.org/rfc/rfc3986.html
- https://portswigger.net/cms/images/aa/91/4d39-article-noramlization_table.png
- https://portswigger.net/cms/images/d3/d9/9cf7-article-hash_delimiter.png
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](../temeller/ps-pf01.md), [PF02](../temeller/ps-pf02.md), [PF03](../temeller/ps-pf03.md), [PF04](../temeller/ps-pf04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** ileri  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Cache kurallarında ayırıcı normalizasyon ve yanlış paylaşım

## Araştırmanın katkısı ve okuma sınırı

Martin Doyhenard'ın **Gotta cache 'em all** yazısı 8 Ağustos 2024, 22:27 UTC'de yayımlandı; sayfa 8 Ocak 2026, 12:21 UTC güncellemesini gösteriyor. Katkısı, URL ayırıcıları ve normalizasyon farklarını cache kurallarıyla birlikte incelemektir: hangi yanıtın üretildiği ile hangi anahtara yerleştirildiği ayrı sorulardır. [Birincil araştırma](https://portswigger.net/research/gotta-cache-em-all)

HTML gövdesinin bütün teknik başlıkları okundu. Sonraki görsel incelemede normalizasyon tablosunun 12 ve `#` ayırıcı tablosunun 18 hücresi doğrudan görüntülenerek bağımsız karşılaştırıldı. Bu, kaynakta görülen tarihsel tablonun okunmasıdır; vendor davranışının yeniden üretilmesi değildir. Diğer görseller için ayrı okuma raporu vardır; bu dersteki bağımsız hücre kontrolü yalnız iki tabloyu kapsar. Konuşma, PDF ve bağlı depolar ayrıca incelenmedi; kaynak **kısmen okundu** durumunda tutulur. Ürün adları ve tarihsel gözlemler, kurulu güncel sürümde zafiyet olduğu anlamına gelmez. Yeni ağ testi veya tarayıcı deneyi yapılmadı; ders **açıklama amaçlıdır**.

## Üç ayrı karar ve korunacak değişmez

Özgün düşünce modelimizde `P(r)` origin'in isteğe verdiği anlam, `K(r)` ortak cache anahtarı, `S(r, yanıt)` ise saklama kararıdır. Güvenlik için yalnız anahtarın kararlı olması yeterli değildir. Aynı anahtar altında yeniden kullanılan iki yanıt, ilgili kullanıcı ve temsil bağlamı bakımından birbirinin yerine geçebilmelidir. Saklanması yasak bir yanıt için doğru anahtar hesaplanması da problemi çözmez.

Bir katalog yanıtının dili değiştiğinde key aynı kalırsa yanlış temsil paylaşılabilir. Profil yanıtı aktöre göre değişirken dosya uzantısı yüzünden ortak cache'e alınırsa özel içerik paylaşılabilir. İlkinde yanıtı değiştiren etkili girdi, ikincisinde yanıtın paylaşılabilirlik kararı kaybolur. Bunlar öğretim örnekleridir; araştırmadaki hedeflerden alınmış kanıt değildir.

RFC 9111 yöntem/URI, temsil varyantları, saklama ve yeniden kullanım koşullarını ayrı ele alır. Buradaki üç fonksiyon tam HTTP cache standardını modellemez: tazelik, validator, koşullu istek, `Vary`, bölgesel edge ve uygulama içi cache davranışı ayrıca gerekir. [RFC 9111 §2–4](https://www.rfc-editor.org/rfc/rfc9111.html#section-2)

## Ayırıcı hangi katmanda anlam kazanır

Bir URL'nin ham yazımı ile yönlendiricinin kullandığı yol aynı olmayabilir. Kaynak, origin ve cache tarafındaki delimiter davranışlarını ayrı başlıklarla inceler. Öğretim açısından önemli ayrım, bir karakteri **görmek** ile onu **yolun sonu olarak yorumlamak** arasındadır. [Delimiters bölümü](https://portswigger.net/research/gotta-cache-em-all)

Yalnız yerel bir kâğıt modeli düşün: origin sözleşmesi `/profile` sonrasındaki `;` bölümünü parametre sayıyor; cache ise bütün son segmentin uzantısına bakıyor. `/profile;theme.css` için origin profil üretirken cache statik kaynak sınıfı seçebilir. Bu sonuç Spring, Rails veya belirli bir proxy'nin her yapılandırması için söylenmez; modelde kuralları baştan biz seçtik.

Origin ayırıcı hipotezini sınarken aynı gövde döndü diye kesin karar verme. Farklı yollar aynı hata sayfasına, aynı handler'a veya önceden saklanmış nesneye gidebilir. İyi bir yerel kontrol, gerçek route seçimini ve üretilen sentetik marker'ı birlikte kaydeder. Cache ayırıcı hipotezinde de saklama, anahtar eşitliği ve tekrar kullanımı ayrı gözlenmelidir. Tek bir `HIT` başlığı bütününü göstermez.

## Decode ve dot-segment sırası

Yüzde kod çözme, bileşen ayırma ve `.`/`..` segmentlerini çözme aynı işlem değildir. RFC 3986, ayrılmış karakterlerin kodlanmış biçimiyle ham biçiminin genel olarak eşdeğer sayılamayacağını açıklar. Bileşen sınırını bulmadan çözmek veri karakterini yapısal ayırıcıya dönüştürebilir. [RFC 3986 §2.2–2.4](https://www.rfc-editor.org/rfc/rfc3986.html#section-2.2)

Kâğıt üzerinde iki işlem sırası yaz: önce segmentlere ayırıp sonra her segmenti çözmek; önce bütün yolu çözüp sonra segmentlere ayırmak. Kodlanmış eğik çizginin ilkinde segment içi veri, ikincisinde yeni segment sınırı olması mümkündür. Sonuç ancak uygulamanın kabul sözleşmesiyle belirlenir. “İki kez decode daha güvenli” kuralı yoktur; bir katmanın çıkışının hâlâ kodlanmış olup olmadığı açık olmalıdır.

Araştırmanın decoding ve dot-segment tespit bölümleri, bu farkların ayrı karşılaştırılmasını ister. Bizim kontrol tasarımımızda sırayla yalnız bir özellik değişir: sıradan segment, kodlanmış harf, kodlanmış ayırıcı, dot segmenti. Her karşılaştırmada origin yolu, cache key ve store kararı kaydedilir. Hepsini tek girdide değiştirmek hangi dönüşümün etkili olduğunu belirsizleştirir.

## Tarihsel vendor matrislerini okumak

### Normalizasyon tablosu ve eşdeğerlik yükü

Kaynak, `/hello/..%2fworld` girdisi çevresinde aşağıdaki iki ürün grubunu gösterir. Hücre yazımları görseldeki büyük `F` ile korunmuştur; iki grubun satır hizası belirli bir cache–origin kurulumunun uçtan uca sınandığı anlamına gelmez. Sürüm ve yapılandırma matriste belirtilmez. [Doğrudan okunan normalizasyon görseli](https://portswigger.net/cms/images/aa/91/4d39-article-noramlization_table.png)

| Cache grubu | Görseldeki sonuç | Origin grubu | Görseldeki sonuç |
|---|---|---|---|
| CloudFlare | `/hello/..%2Fworld` | Apache | `/hello/..%2Fworld` |
| CloudFront | `/world` | NginX | `/world` |
| GCP | `/hello/..%2Fworld` | IIS | `/world` |
| Azure | `/world` | Gunicorn | `/hello/..%2Fworld` |
| Imperva | `/world` | OpenLite | `/world` |
| Fastly | `/hello/..%2Fworld` | Puma | `/hello/..%2Fworld` |

Bu görselin öğretim değeri “hangi ürün güvensiz?” listesi vermesi değildir. Örneğin GCP ve IIS hücreleri bu girdi için farklı yazımlar gösterir. Buradan çıkarılabilecek hipotez, iki katmanın dönüşüm sırasının eşdeğerlik sınırını ayrı çizmesidir. Cache'in hangi temsili key için, hangisini saklama kuralı için kullandığı, origin'e gerçekten ne ilettiği ve uygulamanın hangi route'u seçtiği matriste yoktur. Dolayısıyla hücreleri yan yana koyarak bir kurulumda yanlış paylaşım sonucuna varılamaz. Aynı yazımı gösteren iki hücre de başka girdilerde veya ayarlarda genel uyum kanıtı vermez.

### Ayırıcı tablosunda üç ayrı sonuç

İkinci görsel “Is # a delimiter?” sorusunu key parser, origin sunucusu ve framework için ayrı sorar. `YES`, kaynak deneyindeki ayırıcı yorumunu; `NO`, bu yorumun görülmemesini; `ERROR`, hata sonucunu gösterir. Hata türü ve katmanı yalnız hücreden çıkarılamaz. `ERROR` değerini `NO` ile birleştirmek kabul edilen girdi dili ile reddedilen girdiyi karıştırır. [Doğrudan okunan ayırıcı görseli](https://portswigger.net/cms/images/d3/d9/9cf7-article-hash_delimiter.png)

| Key parser | Sonuç | Origin server | Sonuç | Framework | Sonuç |
|---|---|---|---|---|---|
| CloudFlare | NO | Apache | ERROR | Spring | ERROR |
| CloudFront | YES | NginX | YES | Rails | YES |
| GCP | ERROR | IIS | ERROR | Django | NO |
| Azure | YES | Gunicorn | YES | Flask | YES |
| Imperva | NO | OpenLite | NO | Express | NO |
| Fastly | NO | Puma | YES | Laravel | YES |

Buradaki üç sütun grubu bağımsız sınıflardır; aynı satırda yazmaları o üç bileşenin birlikte çalıştırıldığını göstermez. Ayrıca URL'deki fragment ile bir downstream parser'a ulaşan karakteri ayırmak gerekir. Standart URI çözümlemesinde fragment, kaynağa erişimden önce ayrılır. Normal tarayıcı gezinmesinde adres çubuğuna `#` eklemek, ham `#` işaretinin HTTP hedef yoluna gönderildiğini göstermez. Kodlanmış karakterin hangi katmanda çözüldüğü ve key'in hangi temsil üzerinden üretildiği ayrıca bilinmelidir. Bu not böyle bir HTTP isteği üretmedi. [RFC 3986 §3.5](https://www.rfc-editor.org/rfc/rfc3986.html#section-3.5)

**Tablo okuma alıştırması:** Bir rapor “GCP ve CloudFlare ikisi de `#` için olumsuz; aynı davranırlar” diyor. İki hücreyi kullanarak hatayı bul ve gerçek bir uyumluluk kontrolünün üç gözlemini yaz.

> **Success:** Gerekçeli çözüm
> GCP hücresi `ERROR`, CloudFlare hücresi `NO`; kaynak bunları eşit sınıflamıyor. İlk gerekli gözlem, girdinin kabul edilip edilmediği ve hatanın hangi katmanda oluştuğudur. İkinci gözlem origin'e ulaşan gerçek yol/temsil; üçüncüsü kullanılan cache key ile lookup/store kararıdır. Yetki bağlamı ve yeniden kullanılan yanıt ayrıca bilinmeden farklı parser sonucu güvenlik etkisi sayılmaz. Bu cevap tablo yorumudur; güncel ürün testi değildir.

## Statik uzantı dizin ve dosya kuralları

Araştırma statik uzantı, statik dizin ve belirli statik dosya adlarını ayrı saklama aileleri olarak ele alır. [Arbitrary Web Cache Deception](https://portswigger.net/research/gotta-cache-em-all) Bu ayrımın öğretim karşılığı, politikanın hangi temsili okuduğunu yazmaktır:

| Kural ailesi | Basit politika | Sınanacak anlam farkı |
|---|---|---|
| Uzantı | Son segment `.css` ile bitiyor | Origin o segmenti gerçekten statik dosya sayıyor mu? |
| Dizin | Yol `/assets/` altında | Normalizasyon öncesi ve sonrası aynı route ailesi mi? |
| Dosya | Ad tam olarak belirli ortak kaynak | Eşleşme yapılan biçim origin'e iletilen biçimle aynı mı? |

İki normalizasyon yönünü karıştırma. Cache normalize edip origin ayırıcıda duruyorsa cache'in gördüğü statik yol origin'in gördüğü özel route'tan ayrılabilir. Origin normalize edip cache ham dizin önekine bakıyorsa statik görünümden dinamik route'a geçiş olabilir. İkinci durumda birinci yönün kontrolünü tekrarlamak yeterli değildir.

Deception için kişiselleştirilmiş yanıtın yanlış sınıflandırılması, ortak saklama ve başka aktöre tekrar kullanım birlikte gerekir. Tarayıcıyla taşınan URL'nin istemci tarafından değiştirilmeden gerekli anlama ulaşması da bir ön koşuldur. Ham fragment işareti HTTP hedefinin parçası olarak gönderilmez; tarayıcının ağ isteğiyle adres çubuğunu aynı veri sanma. Bu sınırlılık, ham istek aracındaki gözlemin kullanıcı akışına doğrudan taşınmasını engeller.

## Anahtar normalizasyonu ve yanlış eşdeğerlik

Cache key normalizasyonu, farklı yazımları tek sınıfa toplar. Bu ancak origin yanıtı bakımından eşdeğer yazımlar birleşiyorsa doğrudur. Özgün karşıörnek: origin ilk `lang` parametresini seçerken key bütün query çiftlerini sıralıyorsa, farklı dil kararları aynı anahtara düşebilir. AP05 bunu dar bir bellek modeliyle gösterir; burada araştırmanın bütün CDN mekanizmaları doğrulandı sonucu çıkarılmaz.

Araştırmanın mapping, back-end delimiter ve front-end delimiter bölümleri aynı soruyu farklı kesilme noktalarıyla sorar: origin'in etkili kabul ettiği bilgi key içinde korunuyor mu; key'in aynı saydığı yazımlar origin'de gerçekten eşdeğer mi? [Arbitrary Web Cache Poisoning](https://portswigger.net/research/gotta-cache-em-all)

“Normalizasyonu tamamen kapat” tek geçerli düzeltme değildir. Ortak ayrıştırılmış nesneden hem origin kararı hem key üretmek, kabul edilen dar dilde güvenli olabilir. Bunun karşı kanıt yükü vardır: key'in attığı alanın hiçbir downstream tüketicide etkili olmadığı gösterilmelidir. Sonradan eklenen bir özellik, eski eşdeğerlik varsayımını bozabilir.

## Ne saklandı nerede saklandı ve etki zinciri

Cache-What-Where fikrini iki yetenek olarak oku: yanıtı seçebilme ve bu yanıtın yerleştirildiği anahtarı etkileyebilme. Birleşmeleri araştırma yönü verir; tek başına hesap ele geçirme kanıtı vermez. [Cache-What-Where](https://portswigger.net/research/gotta-cache-em-all)

Örneğin kendi tasarladığımız sistemde yanlış key altında metin saklanması, henüz tarayıcının onu script olarak kabul etmesi demek değildir. Kaynağın çağrıldığı bağlam, içerik türü, yanıt kodu, yönlendirme zinciri ve tarayıcı politikaları ayrıca değerlendirilir. Bu derste yanlış içerik, özel veri paylaşımı ve aktif kod yürütme farklı etki basamaklarıdır; biri gözlenince diğerleri doldurulmaz.

## Düzeltme ve regresyon tasarımı

Kişisel route için ortak cache lookup ve store kararlarını birlikte ele al. Yanıta `private` veya `no-store` eklemek, eski yanlış kaydın artık sunulmadığını tek başına göstermez. Dağıtım planında eski nesnelerin geçersizleştirilmesi ve bütün katmanların kural önceliği incelenmelidir. `no-cache` ise saklamama anlamına gelmez. [RFC 9111 §5.2.2](https://www.rfc-editor.org/rfc/rfc9111.html#section-5.2.2)

Yerel regresyon tasarımında iki aktörü iki sırayla çalıştır: Ece→Can ve Can→Ece. Her biri kendi profile marker'ını almalı; ortak katalog gerçekten paylaşılabilmelidir. Böylece bütün cache'i devre dışı bırakmanın davranışı düzeltse bile işlevsel gereksinimi kaybettirdiği anlaşılır. Ham/normalize yol çiftleri, tekrarlı query ve eski key sürümü ayrı sınırlı test grupları olur. Bu bölüm deney tasarımıdır; yeni test yürütülmedi.

## Çözümlü alıştırmalar

**Kolay — Tahmin:** `HIT` geldi ve ilk aktörün marker'ı yine ilk aktöre döndü. Veri sızıntısı kanıtlandı mı?

> **Success:** Gerekçeli çözüm
> Hayır. Başka yetki bağlamına yanlış yeniden kullanım gösterilmedi. Aynı aktörün beklenen marker'ı görmesi normal davranışla uyumludur. İkinci sentetik aktör, soğuk origin beklentisi ve key/store gözlemi gerekir.

**Orta — Hata bul:** Anahtar normalize yoldan üretiliyor, origin ham yolu ayrı parser ile işliyor. “Anahtar kanonik olduğu için güvenli” yorumunun eksik öncülünü yaz.

> **Success:** Gerekçeli çözüm
> Kanonik biçimde birleşen her çift için origin yanıtları aynı güvenlik bağlamında değiştirilebilir olmalıdır. Kanonik yazım seçmek bu eşdeğerliği kanıtlamaz. Düzeltme ortak semantik sözleşme veya belirsiz girdinin reddidir.

**Zor — Tasarım:** Kod yazmadan dört satırlık bir regresyon tablosu hazırla: public aynı temsil, public farklı dil, iki aktörün profili, bayat eski key. Her satıra beklenen reuse kararını ekle.

> **Success:** Gerekçeli çözüm
> Aynı public temsil paylaşılabilir; farklı etkin dil ayrı tutulur; iki profil ortak cache'ten servis edilmez; eski yanlış key yeni politikayla bulunmamalı veya güvenle geçersizleştirilmelidir. Son satır düzeltmenin yalnız yeni kayıtları etkilemesi hatasını yakalar. Bu tablo tam CDN doğrulaması değildir.

## İlgili dersler ve kaynak kapsamı

Mevcut kavram haritası Web Cache CDN ve Host Tabanlı Güvenlik (bu derleme dışında); çalışan dar karşılaştırma [AP05 - Cache Anahtarı ve Normalleştirme Karşılaştırma Düzeneği](../uygulamalar/ps-ap05.md). AP05'te doğrulanan davranışlar bu yazıdaki vendor tablolarına veya tarayıcı zincirlerine aktarılmaz. Kullanıcı öğrenme ve Academy hesap durumu bilinmiyor. Video, PDF ve depolar açık okuma kuyruğunda korunur. İki vendor matrisi doğrudan okundu; bu işlem yeni bir exploit veya CDN deneyi değildir. Diğer görsellerin ayrı okuma kaydı, bütün kaynağın ya da bağlı materyalin tamamlandığı sonucuna çevrilmez.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/research/gotta-cache-em-all)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9111.html)
- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc3986.html)
- [portswigger.net](https://portswigger.net/cms/images/aa/91/4d39-article-noramlization_table.png)
- [portswigger.net](https://portswigger.net/cms/images/d3/d9/9cf7-article-hash_delimiter.png)
