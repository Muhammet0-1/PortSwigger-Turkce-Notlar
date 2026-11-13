---
id: ps-r7ddf432c65af
title: Etiket adından DOM verisine ve yeni yorumlayıcıya geçiş
tur: ders
seviye: ileri
on_kosullar:
- PF02
- PF05
- PF06
- PF10
kaynaklar:
- https://portswigger.net/research/whats-in-a-tag-name-javascript-apparently
- https://dom.spec.whatwg.org/
- https://html.spec.whatwg.org/multipage/parsing.html
- https://tc39.es/ecma262/multipage/ecmascript-language-lexical-grammar.html
- https://html.spec.whatwg.org/multipage/webappapis.html
- https://developer.mozilla.org/en-US/docs/Web/API/Element/part
- https://developer.mozilla.org/en-US/docs/Web/API/HTML_Sanitizer_API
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

# Etiket adından DOM verisine ve yeni yorumlayıcıya geçiş

## Araştırma katkısı ve kanıt sınırı

Gareth Heyes'in 25 Ağustos 2026 tarihli [araştırması](https://portswigger.net/research/whats-in-a-tag-name-javascript-apparently), element adının da uygulamanın kullandığı denetlenmemiş veri kaynaklarından biri olabileceğini gösterir. Etiket adı, attribute değeri ve token listesi farklı görünümler olsa da tehlike verinin daha sonra hangi yorumlayıcıya verildiğine bağlıdır. Yazıdaki odak, attribute değiştirme, yeniden HTML oluşturma ve token listesi varyantlarını aynı dönüşüm zincirinin ayrı yolları olarak okuyacağız. Kaynağın “bütün tarayıcılar” gözlemi sürüm matrisi değildir; yapay zekânın önerdiği varyantlar da bağımsız güvenlik kanıtı sayılmaz.

HTML gövdesinin tamamı okundu; makaleye ait teknik görsel yok. Demo bağlantıları ziyaret edilmedi ve örnekler çalıştırılmadı. Aşağıdaki zararsız kâğıt modeli bize aittir. Ön bilgi: [HTML, DOM ve veri akışı](../temeller/ps-pf05.md).

## Etiket adı → DOM görünümü → tüketici dönüşüm zinciri

İncelemeyi dört sütuna böl: gelen karakterler, parserın ürettiği nesne, uygulamanın okuduğu özellik, son tüketicinin beklediği dil. Bir özelliğin adında `name` bulunması onun güvenilir kimlik olduğu anlamına gelmez. Kullanıcı markup sağlayabiliyorsa element adının bazı kısımlarını da seçebilir. Uygulama bu değeri metin olarak gösterdiğinde başka, handler metnine eklediğinde başka sözleşme gerekir.

Kâğıt üzerinde bir HTML belgesindeki zararsız `<DEMO-NOTE>` başlangıcını ele al. HTML tokenizerı ASCII büyük harfleri küçültür. Elementin saklanan yerel adı `demo-note` olur; `localName` bunu döndürür. `tagName` ise HTML namespace'indeki element HTML belgesindeyse ASCII büyük harfli görünüm sunar: `DEMO-NOTE`. Başka namespace veya XML belge bağlamına aynı sonuç taşınamaz. Bunlar yalnız ilgili [HTML tokenizer](https://html.spec.whatwg.org/multipage/parsing.html#tag-name-state) ve [DOM Element](https://dom.spec.whatwg.org/#interface-element) kurallarından çıkarılmış beklentilerdir; yeni browser testi değildir.

Bu örnekte kaybolan harf biçimi, bir güvenlik filtresinin rastgele `lower()` çağrısıyla telafi edebileceği evrensel bir işlem değildir. Unicode genel harf dönüşümü ile ASCII dönüşümü farklıdır. Ayrıca metin parserının hata toparlaması ile `createElement` gibi bir API'nin girdi kabul kuralları aynı sözleşme değildir. Test raporunda “DOM kabul etti” demek yerine hangi giriş yolunun kullanıldığını yazmak gerekir.

Kaynağın yeniden markup oluşturma yolu da bu ayrımı kullanır: etiket-adı durumunda saklanan bir karakter daha sonra yeni HTML metninin başlangıç sözdizimi olabilir. Tokenizerın o durumdaki “diğer karakteri ada ekle” davranışı, `<` karakterini adın içinde taşıyabilmesini açıklar; bu, yazarlara önerilen geçerli etiket sözdizimi veya bütün DOM oluşturma API'leri için kabul garantisi değildir. `localName` değerini yeni HTML'ye katmak bu nedenle pasif bir kopyalama olarak değerlendirilmez. [Güncel Sanitizer API belgesindeki](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Sanitizer_API#sanitization_methods) `setHTMLUnsafe()` da sanitizer verilmeden güvenli temizleme vaadi taşımaz. API adında `HTML` bulunması, taşınan verinin güvenilirliğini değiştirmez.

## Bir dilin ayırıcısı başka dilin verisi olabilir

HTML etiket-adı durumunda belirli ASCII boşluklar ve ayırıcılar işlem yolunu değiştirir; diğer karakterlerin çoğu ada eklenir. Buradan “görünmez karakter temizlendi” sonucu çıkmaz. ECMAScript'in [satır sonlandırıcı tablosu](https://tc39.es/ecma262/multipage/ecmascript-language-lexical-grammar.html#sec-line-terminators), U+2028 ve U+2029'u ayrıca tanır. HTML adında taşınan veri sonraki aşamada JavaScript kaynak metni yapılırsa iki dilin sınıflandırmaları artık birlikte değerlendirilmelidir. TC39 sayfası yaşayan taslaktır; bu okuma bütün dilin veya browserların uyumluluk denetimi değildir.

Özgün savunma çıkarımı şudur: ilk parserın başarılı olması ikinci dil için doğrulama sağlamaz. Bir adın yalnız ASCII harflerden oluşmasını istemek yararlı bir iş kuralı olabilir, ancak son tüketiciyi kod derleyicisi yapmak hâlâ gereksiz bir yetkidir. Daha sağlam tasarım, sınırlı bir adın sabit bir davranış tablosundan işlev seçmesi ve bilinmeyen adın reddedilmesidir. Tablo değerleri kullanıcı tarafından üretilen kaynak metni değil, geliştiricinin oluşturduğu fonksiyon nesneleri olmalıdır.

## Attribute görünümü ve handler derleme sınırı

Araştırmadaki `value`, `nodeValue` ve `textContent` yollarını üç ayrı temizleyici gibi düşünme. Attribute düğümünde aynı değerin farklı API görünümlerine ulaşılabilir. Özellikle `textContent` adının güvenli kullanımı nesnenin türüne bağlıdır: bir gösterim elementine düz metin yazmak ile olay attribute'unun metnini değiştirmek aynı işlem değildir.

[HTML event handler kuralları](https://html.spec.whatwg.org/multipage/webappapis.html#event-handler-content-attributes), handler content attribute metnini JavaScript işlev gövdesi bağlamında ele alır; attribute değişimi ile handler durumunun eşleştirilmesinde CSP kontrolü de vardır. Bu nedenle yalnız attribute değerinin değiştiğini görmek yürütmeyi kanıtlamaz. Derlenme, olayın gerçekleşmesi ve ilgili politikanın izin vermesi ayrı koşullardır.

Odaklanabilirlik de ayrı bir koşuldur. Kaynaktaki `tabindex` ve düzenlenebilir içerik yolları olayın erişilebilirliğini değiştiren seçeneklerdir; herhangi bir element adının kendiliğinden kod çalıştırdığını göstermez. “İlk attribute handler'dır” varsayımı ise veri düzenine bağımlıdır. Savunma tasarımında attribute konumuna güvenmek yerine açık ad, namespace, izin verilen değer ve tüketici sözleşmesini belirtmek gerekir.

## Token listesi veri deposudur

`classList` ve `part` birer `DOMTokenList` görünümüdür. Kaynağın `part` için kullandığı array benzetmesi JavaScript `Array` türü anlamına gelmez. [Element.part açıklaması](https://developer.mozilla.org/en-US/docs/Web/API/Element/part#value), attribute ile ilişkiyi ve listenin değiştirilebilir içeriğini açıklar. Bir tokenın içinde ilginç metin görünmesi tek başına yürütme değildir. Risk, uygulamanın bu metni bir sonraki aşamada handler, script, URL veya HTML olarak yeniden yorumlamasından doğar.

İşlevin stringe çevrilmesi de aynı ayrımın örneğidir: elde edilen karakterler bir değer olarak tutulabilir; bu karakterlerin yeniden kod yapılması ek adımdır. Denetçi kaynağın türünü, dönüşümün sonucunu ve çağrılan tüketiciyi ayrı kaydederse “liste yazıldı, dolayısıyla XSS” gibi yanlış pozitiflerden kaçınır. Güvenli karşı örnek, tokenı yalnız izinli CSS parça adı seçmekte kullanıp hiçbir kod oluşturma yoluna vermemektir.

## Kontroller ve düzeltme muhakemesi

Özgün, çalıştırılmamış değerlendirme planında önce zararsız sabit element adıyla başlangıç durumunu belirle. Ardından yalnız adın harf biçimini değiştirerek DOM görünümünü karşılaştır. Sonra veri tüketicisini düz metin gösterimine çevir ve beklenen yetki kaybını tartış. Her değişkende aynı anda belge türü, parser ve olay tetikleme biçimini değiştirmek hangi nedenin etkili olduğunu belirsizleştirir.

Beklenen güvenlik özelliği “element adı değişse bile kullanıcı girdisi yeni yürütülebilir kod üretmez” olmalıdır. Bunun için dinamik handler metni üretimini kaldırmak, izinli davranışları sabit işlevlerle eşlemek ve bilinmeyen adları reddetmek birlikte değerlendirilir. CSP ek kontrol sağlar; iş mantığının veri/kod ayrımının yerine geçmez. Bir hata mesajının veya boş ekranın kaybolması tek başına güvenli düzeltme kanıtı değildir: izinli işlevin hâlâ çalışması ve yasak veri akışının kapanması birlikte incelenir.

[AP09](../uygulamalar/ps-ap09.md) bu hipotez–kontrol yaklaşımını öğretir; mevcut modeller burada anlatılan browser zincirini yeniden üretmez. DOM ad çakışması dersinden farkımız, nesne çözümleme önceliğinden ziyade zaten elde edilmiş elementin adının sonraki dil için kaynak yapılmasıdır.

## Çözümlü alıştırmalar

1. **Tahmin:** HTML namespace'indeki aynı element HTML belgesi yerine XML belgesinde okunursa `tagName` için büyük harf garantisi verilebilir mi?
2. **Hata bulma:** Bir inceleme, attribute düğümünün `textContent` alanına yazıldığı için sonucun her durumda düz metin olduğunu söylüyor. Eksik nesne ve tüketici bilgilerini yaz.
3. **Tasarım:** Üç izinli görünüm adını üç sabit işleve bağlayan sistemi kâğıt üzerinde tanımla. Bilinmeyen ad, harf biçimi ve görüntüleme davranışı için üç regresyon beklentisi ekle.

<details><summary>Gerekçeli çözümler</summary>

1. Verilemez. DOM kuralındaki HTML belge koşulu kalkmıştır; genel `tagName = uppercase(localName)` formülü yanlıştır. Sonuç belge ve namespace bilgisiyle açıklanmalıdır.
2. Hedef bir elementin metin içeriği mi, yoksa olay attribute'u mu? Değer yalnız görüntüleniyor mu, handler metnine mi dönüşüyor? Attribute görünümü, son yorumlayıcının yetkisini azaltmaz; olay ve CSP koşulları da kanıtlanmalıdır.
3. Örneğin `summary`, `detail`, `help` dışındaki adlar hata üretir; eşleme değerleri geliştirici fonksiyonlarıdır. Harf biçimi için tek açık politika seçilir: tam eşleşme veya tanımlı ASCII normalizasyon. Görünen ad düz metindir. Regresyonlar bilinmeyen adın hiçbir işlev çağırmaması, izinli adın tek doğru işlevi çağırması ve gösterim metninin yeni markup/kod yapılmamasıdır. Bunlar önerilen kabul ölçütleridir; bu derste uygulama veya test yazılmadı.

</details>

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/research/whats-in-a-tag-name-javascript-apparently)
- [dom.spec.whatwg.org](https://dom.spec.whatwg.org/)
- [html.spec.whatwg.org](https://html.spec.whatwg.org/multipage/parsing.html)
- [tc39.es](https://tc39.es/ecma262/multipage/ecmascript-language-lexical-grammar.html)
- [html.spec.whatwg.org](https://html.spec.whatwg.org/multipage/webappapis.html)
- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/Element/part)
- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Sanitizer_API)
