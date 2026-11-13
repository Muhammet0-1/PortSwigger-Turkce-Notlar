---
id: ps-r9cb9dc5b4250
title: URL userinfo alanında görünür adres DOM verisi ve sink sınırı
tur: ders
seviye: ileri
on_kosullar:
- PF02
- PF05
- PF06
- PF10
kaynaklar:
- https://portswigger.net/research/concealing-payloads-in-url-credentials
- https://url.spec.whatwg.org/
- https://dom.spec.whatwg.org/
- https://html.spec.whatwg.org/multipage/nav-history-apis.html
- https://portswigger.net/cms/images/79/ea/ed76-article-article.png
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

# URL userinfo alanında görünür adres DOM verisi ve sink sınırı

## Kaynak katkısı ve tarihsel sınır

Gareth Heyes’in 23 Ekim 2024 tarihli [yazısı](https://portswigger.net/research/concealing-payloads-in-url-credentials), URL’nin kullanıcı bilgisi bölümünün görünür adres ile uygulamanın okuduğu değer arasında saklı kalabileceğini inceliyor. Önceki keşif için Johan Carlsson’a atıf yapıyor. Makale Chrome/Firefox için adres çubuğu, aynı origin içi gezinme ve `document.URL` davranışları; Firefox için bazı karakterlerin kodlanması; Safari ve alt kaynak yüklemeleri için farklılıklar bildiriyor. Bunlar **2024 araştırma gözlemleridir**; bu derste güncel tarayıcıda yeniden üretilmedi.

HTML gövdesi ve kapak çizimi okundu. Bağlı demo URL’leri açılmadı; araştırmacının sosyal paylaşımı, Shazzer deneyi ve başka araçlar okunmuş sayılmıyor. Buradaki `.test` alan adlı örnek özgün bir ayrıştırma alıştırmasıdır; bir bağlantı veya çalıştırma talimatı değildir. Kullanıcı/parola alanındaki sözcükler sahte etiketlerdir.

## Aynı URL için dört farklı soru

Örnek metin `https://reader:label@docs.example.test/guide?mode=1#part` olsun. Bir insan adres çubuğuna bakabilir, uygulama bir URL nesnesini okuyabilir, bir günlük sistemi kaydı sadeleştirebilir ve bir yetki kararı origin’i kullanabilir. Bu aktörlerin aynı metni göstermesi gerekmez. İncelemenin ilk adımı “URL görünmüyor” yerine hangi aktörün hangi alanı görmediğini yazmaktır.

| Alan | Özgün örnekte değer | Cevaplamadığı soru |
|---|---|---|
| Scheme | `https` | Kullanıcının kimliği |
| Username | `reader` | Sunucuda oturum açılıp açılmadığı |
| Password | `label` | Değerin gerçek credential olup olmadığı |
| Host | `docs.example.test` | Sayfadaki her verinin güvenilirliği |
| Path | `/guide` | Sayfa kodunun güvenli sink kullanması |
| Query ve fragment | `mode=1`, `part` | Başka alanlarda veri bulunmadığı |

WHATWG URL modeli HTTP(S) origin’ini scheme, host ve port üzerinden kurar; userinfo bu tuple’a eklenmez. Serializer ise URL’de credential alanları varsa onları çıktıya katabilir. Bu nedenle “aynı origin” ile “aynı gösterim” arasında eşitlik kurulamaz. [URL origin ve serializer](https://url.spec.whatwg.org/#origin)

Özgün senaryoda yalnız query ve fragment’i silen bir “temiz URL” işlevi vardır. İşlev gerçekten bu iki alanı kaldırsa bile kullanıcı bilgisi, yol veya başka bileşenlere dair sözleşme üretmez. Alan seçimini güvenlik filtresi gibi adlandırmak hatalıdır. İnceleme, hangi bilginin neden gerekli olduğunu sorarak başlar: başlıkta yalnız host gösterilecekse bütün URL’nin kod üretimine taşınmasının meşru bir nedeni olmayabilir.

## document.URL ile location arasında standart ve gözlem

Makalenin şaşırtıcı gözlemi, `document.URL` ile `location` gösteriminin bazı koşullarda ayrışmasıdır. Güncel DOM, `Document.URL` için belgenin URL’sinin serileştirilmesini tanımlar; HTML’de `Location.href` de ilgili belgenin URL’sini serileştirir. Bu tanımlar, tarihsel örnekte görülen ayrışmayı bütün tarayıcıların uyması gereken kalıcı bir kural olarak sunmaya izin vermez. [DOM Document.URL](https://dom.spec.whatwg.org/#dom-document-url), [HTML Location](https://html.spec.whatwg.org/multipage/nav-history-apis.html#the-location-interface)

Bu dersin çıkarımı şudur: uygulama savunmasını bir adres çubuğu gizleme davranışına veya iki API’nin tesadüfi farkına bağlamak kırılgandır. Bir davranışı bugüne taşımak isteyen inceleme, tarayıcı sürümü, ilk gezinme, yönlendirme zinciri, kullanılan getter ve belgenin etkinliği gibi koşulları açık kaydetmelidir. Burada bunların hiçbirine yeni çalışma zamanı kanıtı eklenmemiştir.

[Kapak](https://portswigger.net/cms/images/79/ea/ed76-article-article.png) URL içindeki veri ile üzeri çizilmiş göz simgesini birlikte gösteren bir çizimdir. Adres çubuğunda gizlilik fikrini anlatır; tarayıcı ekran görüntüsü veya standart uygunluk testi değildir. Görsel okundu diye HTML’de anlatılan bütün kombinasyonları çalışmış saymak hatalı olur.

## Veri akışı ve sink sınırı

Saklı userinfo tek başına DOM XSS değildir. Özgün inceleme şemamız dört gerekli bağı ayrı tutar: bir taraf alanı etkileyebilir; sayfa o alanı okur; değer yürütülebilir veya yapısal bağlama ulaşır; o bağlamın koruması etkisizdir. İlk iki bağ gözlenmişse yalnız veri ulaşılabilirliği kanıtlanmıştır. Son ikisi olmadan “kod çalıştı” sonucu yazılmaz.

Bir yardım sayfasının URL’yi düz metin olarak göstermesi ile URL’den JavaScript kaynak metni üretmesi farklı tasarımlardır. Metin gösteriminde de kişisel/veri gizleme politikası gerekebilir, fakat bu tek başına kod yürütme demek değildir. Günlüklerde userinfo’nun kayda girmesi ayrı bir veri ifşası incelemesidir; burada gerçek credential toplanmadı ve varlığı varsayılmadı.

Makaledeki query/fragment kaldırma yaklaşımını güvenli bir parser’la değiştirmek yararlıdır, ancak parser da yetki vermez. Ayrıştırma “bu username alanıdır” der; uygulama “bu kullanımda username kabul etmiyorum” kararını ayrıca alır. Değer sonrasında HTML, JavaScript veya başka bir dile yerleştirilecekse o bağlamın kuralları da ayrı kalır. Böylece tek bir `sanitize` adı altında üç farklı görevin belirsizleşmesi önlenir.

## Göreli URL ve nesne özellikleri

WHATWG göreli çözümleme algoritmasının ilgili dalı, base URL’nin kullanıcı adı/parola alanlarını kopyalar. Bu, bütün URL biçimlerinin her durumda miras aldığı anlamına gelmez. URL sınıfındaki username/password özellikleri de ayrıştırılmış alanları temsil eder. [Göreli durum ve URL sınıfı](https://url.spec.whatwg.org/#relative-state)

Özgün senaryoda uygulama “ayar nesnesi” sandığı değerin gerçekte bir anchor olduğunu fark etmezse, özellik adları beklenen sözleşmeyi taklit edebilir. Bir nesnede `username` bulunması onun güvenilir bir oturum kaydı olduğunu ispatlamaz. Önce nesnenin nereden geldiği ve uygulamanın kendi tuttuğu veriyle ilişkisi sorgulanır. DOM’dan isim üzerinden seçilmiş bir nesneyi güvenilir yapılandırma yerine koymamak, bu karışıklığı kaynağında azaltır.

Burada iki hata ailesini ayırmak gerekir: URL’nin beklenmeyen alanını okumak ve beklenmeyen türde nesneden okumak. Birincisine userinfo politikası, ikincisine güvenilir veri sahipliği ve açık nesne sınırı cevap verir. Biri düzeltilince diğerinin otomatik çözüldüğü varsayılmaz. Makalenin DOM clobbering bağlantısı bu ayrımı öğretmek için değerlidir; mevcut DOM dersine yeni doğrulanmış exploit eklemez.

## Düzeltme ve negatif kontrol taslağı

Bir ürün tasarımında userinfo gerekmiyorsa, ayrıştırılmış username/password alanlarının boş olması kabul ölçütü yapılabilir. Görünen metinden `@` işareti silmek aynı sözleşme değildir. Gerekliyse, veri akışının kapsamı belirlenmeli ve günlüklerde neyin saklanacağı kararlaştırılmalıdır. Hiçbir durumda userinfo içeriği sunucunun verdiği doğrulanmış kimliğin yerine kullanılmamalıdır.

Yerel bir gelecekteki test planında normal kimliksiz URL, sahte userinfo içeren URL, göreli URL ve açıkça mutlak yeni URL ayrı fixture olurdu. Sonuç yalnız “kabul/ret” değil, ayrıştırılmış alanlar ve son sink türüyle kaydedilirdi. Aynı origin kontrolünden geçen URL’nin userinfo politikasında reddedilmesi beklenen bir sonuç olabilir; bu bir parser tutarsızlığı değildir.

Yanlış pozitif kontrolü için düz metin gösterimi ile kod üretimi ayrılır. Bir uyarı kutusunun görülmesi de tek başına hangi belgenin yetkisiyle işlem yapıldığını göstermez. Ek olarak normal gezinme ile alt kaynak yüklemesi aynı tarayıcı davranışı sayılmaz. Makalenin Chrome alt kaynak notunu her navigation yoluna genellemek ters yönde bir hatadır.

## Çözümlü alıştırmalar

1. **Tahmin:** Örnek URL’nin query ve fragment alanları kaldırıldı. Username ve host değerlerinin hangisi değişir?
2. **Hata analizi:** Bir ekip “adres çubuğunda parola görünmüyor, dolayısıyla DOM kodu okuyamaz” diyor. Hangi iki kanıt türü karıştırılmıştır?
3. **Tasarım:** Bir bağlantı önizleyicisi yalnız HTTPS ve sabit bir host kümesi kabul ediyor. Userinfo gerekmiyor. Kabul sözleşmesine ve günlük politikasına ikişer ölçüt ekle.

<details><summary>Gerekçeli çözümler</summary>

1. İkisi de bu işlem nedeniyle değişmez. İşlem farklı bileşenleri hedefler; kaldırılan alanların listesi bütün URL’nin güvenli olduğu sonucunu vermez.
2. Kullanıcı arayüzündeki sunum ile programatik veri erişimi karıştırılmıştır. Birincisi için ekran gözlemi, ikincisi için kullanılan API’nin değeri gerekir. Bunlar da son sink’te tehlikeli yorumlama olduğunu ayrıca kanıtlamaz.
3. Örnek kabul ölçütleri: ayrıştırılmış username ve password boş olmalı; parser sonucu üzerinde scheme/host/port politikası açık uygulanmalı. Günlük ölçütleri: ham userinfo saklanmamalı; ret nedeni gerçek değeri tekrar yazmadan alan sınıfıyla ifade edilmeli. Gerekli durumlarda korunan bir kanıt alanı tasarlamak ayrı, yetkili bir veri işleme kararıdır.

</details>

## İlgili öğrenme hattı

[URL doğrulama dersi](ps-r5715c72a6529.md) parser sonucuyla hedef politikasını; [DOM ad çakışması dersi](ps-r88c7c75c4544.md) nesne türü ve sahipliğini işler. [AP09](../uygulamalar/ps-ap09.md) hipotezi dar bir modelde sınama yöntemini verir; bu yeni makalenin browser davranışını doğrulamaz.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/research/concealing-payloads-in-url-credentials)
- [url.spec.whatwg.org](https://url.spec.whatwg.org/)
- [dom.spec.whatwg.org](https://dom.spec.whatwg.org/)
- [html.spec.whatwg.org](https://html.spec.whatwg.org/multipage/nav-history-apis.html)
- [portswigger.net](https://portswigger.net/cms/images/79/ea/ed76-article-article.png)
