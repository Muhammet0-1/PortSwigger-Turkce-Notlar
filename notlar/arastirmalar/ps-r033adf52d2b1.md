---
id: ps-r033adf52d2b1
title: Native sanitizer kararında kaynak sahipliği ve tüketim bağlamı
tur: ders
seviye: ileri
on_kosullar:
- PF02
- PF05
- PF06
- PF10
kaynaklar:
- https://portswigger.net/research/bypassing-firefoxs-html-sanitizer-api
- https://www.mozilla.org/en-US/security/advisories/mfsa2022-24/
- https://developer.mozilla.org/en-US/docs/Web/API/HTML_Sanitizer_API
- https://portswigger.net/cms/images/91/4b/e6a7-article-firefox_html_sanitizer_blog_article.png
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

# Native sanitizer kararında kaynak sahipliği ve tüketim bağlamı

## Yerel parser tutarlılığı ile kaynak güven politikasını ayırmak

Gareth Heyes'in 29 Haziran 2022'de yayımlanan, 4 Temmuz'da güncellenen [araştırması](https://portswigger.net/research/bypassing-firefoxs-html-sanitizer-api), Firefox'un dönemin deneysel HTML Sanitizer API'sinde aynı origin'deki kaynağa yapılan SVG `use` referansını inceler. Yazar, veri URL'si ve göreli referans engellerini aşan kaynak kabul koşulunu ve yüklenen içeriğin farklı tüketim bağlamını anlatır. Vaka için gereken özellik, temizlenen metinde doğrudan script bulunmasından ibaret değildir: izin verilen referans daha sonra başka içeriğe yetki verir.

Bütün HTML gövdesi ve kapak görseli doğrudan okundu. Bağlı demo, depo, önceki araştırmalar ve bug ekleri çalıştırılmadı veya okunmuş sayılmadı. Görsel, referansın filtreden geçmesini simgeler; paket kaydı veya güncel browser sonucu değildir. Aşağıdaki üç sınır modeli özgün öğretim tasarımıdır.

Bir temizleyicinin iki farklı soruya cevap vermesi gerekir: “Bu metinden hangi ağaç oluşur?” ve “O ağacın izin verdiği işlemler hangi kaynakları kullanabilir?” Browserın kendi parserını kullanmak ilk soruda uygulamalar arasındaki anlaşmazlık riskini azaltabilir. İkinci soruda ise kaynak sahipliği, içerik türü, değiştirilebilirlik ve tüketici davranışı ayrıca değerlendirilir. Aynı parserla aynı ağaca ulaşmak, ağacın bütün yetkilerinin ürünün iş kuralına uygun olduğunu kanıtlamaz.

## Üç sınır modeli: markup, kaynak ve tüketici

Özgün kâğıt modelinde bir rapor görüntüleyicisi yalnız metin, basit biçimlendirme ve kurumun sabit ikonlarını göstermek istesin. Üç nesneyi birbirinden ayır:

| Sınır | İncelenen karar | Bağımsız soru |
|---|---|---|
| Markup | Hangi element ve attribute kalır? | Çıktı beklenen belge bağlamında mı? |
| Kaynak | Referans hangi nesneye çözülür? | İçeriği kim değiştirebilir? |
| Tüketici | Yanıt nasıl kullanılır? | Metin, indirme, görsel veya aktif belge mi? |

Aynı origin, birinci parti tarafından barındırılmayı gösterir; belirli dosyanın geliştirici tarafından yazıldığı anlamına gelmez. Kullanıcıların dosya yükleyebildiği bir origin'de statik uygulama kodu ile kullanıcı içeriği farklı güven düzeyindedir. Yalnız origin karşılaştırması bu farkı temsil etmez. İzinli sabit ikon kimliklerini uygulamanın belirlemesi, keyfî referans kabul etmekten daha dar bir yetkidir. Bu bir mimari öneridir; seçili araştırmanın uygulanmış yaması olduğu iddiası değildir.

Kaynakta “absolute” diye tarif edilen örneğin yazılı biçimi `//host/path#fragment` düzenindedir: şemayı taban URL'den alan ağ-yolu referansıdır. Açık şeması olan tam URL ile aynı yazım değildir. Güvenlik kararında görünen önek yerine çözümlenen URL, origin ve referansın amaçlanan kullanımını birlikte düşünmek gerekir. Bu ayrım “iki eğik çizgi güvenlidir/güvensizdir” gibi karakter yasak listelerine indirgenemez.

## Attachment başlığı ve bağlama özgü etki

Bir yanıtın indirme amacıyla sunulması ile bütün içerik tüketicilerinde etkisiz olması ayrı iddialardır. Araştırma, dönemin SVG referans tüketiminde `Content-Disposition: attachment` kullanımının beklenen korumayı sağlamadığı bir bağlamı bildirir. Bu gözlem bütün dosya türlerinin, bütün browserların veya bugünün SVG işleyişinin aynı olduğu anlamına gelmez.

Özgün inceleme tablosunda üst düzey gezinme sonucu, alt kaynak yükleme sonucu ve belgeye dahil etme sonucu ayrı satırlar olmalıdır. “Dosyaya tıklayınca indirme başladı” yalnız o gezinme yolunu açıklar. Başka bir tüketim yolunun güvenliğini kanıtlamaz. Buna karşılık dosyanın istenmiş olması da aktif davranış oluştuğunu kanıtlamaz: istek, yanıtın kabulü, içeriğin kullanımı ve güvenlik etkisi ayrı gözlemlerdir.

Bu ayrım [SVG namespace ve sunum bağlamı](ps-r6af8be674919.md) dersiyle birleşir. Önceki dersin dar temsil modeli bir browser sanitizerı değildir. Buradaki tarihsel native API hatasının o modelin testleriyle doğrulandığı söylenemez.

## 2022 deneysel API ve güncel sürüm sınırı

[Mozilla'nın resmî duyurusu](https://www.mozilla.org/en-US/security/advisories/mfsa2022-24/#CVE-2022-34475), Gareth Heyes'in aynı origin'deki SVG `use` referansına ilişkin bulgusunu CVE-2022-34475 olarak kaydeder ve Firefox 102'de düzeltildiğini belirtir. Aynı sayfadaki CVE-2022-34473 farklı bir `xlink:href` kontrol problemidir; iki kayıt birleştirilmemelidir. Duyuru, tarihsel düzeltmeyi bağımsız kaynakla doğrular; bizim browser üzerinde yeniden üretim yaptığımız anlamına gelmez.

Güncel [MDN Sanitizer API açıklamasında](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Sanitizer_API#sanitization_methods) güvenli ve potansiyel olarak güvensiz metotlar ayrılır. `setHTML()` gibi güvenli yollar ile `setHTMLUnsafe()` gibi yapılandırmaya bağlı yollar aynı sözleşme değildir; ikinci grupta sanitizer verilmemesi temizleme garantisi sağlamaz. Sayfa API'yi sınırlı uyumlulukta gösterir. Bu seçili belge okumasından bir browser sürüm matrisi veya uygulamadaki mevcut API desteği çıkarılmadı.

Dolayısıyla “API adında Sanitizer varsa güvenlidir” de “2022'de hatası vardı, hiçbir native API kullanılamaz” da doğru sonuç değildir. Kullanılan metot, yapılandırma, hedef bağlam ve desteklenen sürüm açık yazılmalıdır. Güncel güvenli API sözleşmesini 2022 deneysel uygulamanın birebir adı ve davranışıyla eşitlemek tarihsel ayrımı siler.

## Düzeltme zaman çizelgesini okumak

Makalenin zaman çizelgesi 25 Şubat 2022 raporu, 29 Nisan düzeltmesi, 28 Haziran Firefox 102 yayını ve 29 Haziran makale yayını aşamalarını ayrı verir. Seçili Mozilla duyurusu 28 Haziran sürüm düzeltmesini destekler. Raporun iletilmesi, kod değişikliği, kullanıcıya ulaşan sürüm ve araştırma yayını aynı olay değildir.

Bir kurumun güncel etkilenme durumu için yalnız makale tarihine bakmak yetmez. Dağıtılmış sürüm ve kullanılan özellik ayrıca bilinmelidir. Burada herhangi bir kurumun varlık veya sürüm envanteri incelenmedi. Tarihsel açık için yeni önem seviyesi, kabul veya bounty sonucu üretilmedi.

## Savunma sözleşmesi ve gereksiz aktif içerik

Uygulamaya özgü güvenli sözleşme, gerekli en küçük içerik yetkisini tanımlamalıdır. Yalnız paragraf ve vurgu gerekiyorsa uzak kaynak referansı veya aktif SVG kabiliyeti eklemek işlevsel fayda sağlamadan inceleme alanını genişletir. Dosya barındırma ve uygulama origin'lerini ayırmak da kaynak güveni sorununu azaltabilir; yine de bu tek başına bütün içerik akışlarını güvenli yapmaz.

Özgün regresyon planı dört karşılaştırma içerir: izinli metnin korunması; gereksiz kaynak referansının kaldırılması; aynı origin'de kullanıcıya ait bir nesnenin geliştirici ikonu sanılmaması; hata veya destek yokluğunda içeriğin güvensiz bir alternatif yola sessizce aktarılmaması. Bunlar çalıştırılmış sonuçlar değil, kabul ölçütleridir.

Yanlış pozitifleri engellemek için bir referansın temizleyiciden geçmesini etki kanıtından ayır. Hiç yüklenmeyen, inert tüketilen veya ilgili sürümde güvenli biçimde sınırlandırılan bir referans bu tarihsel zinciri yeniden üretmez. [AP09](../uygulamalar/ps-ap09.md) dar modelin neyi gösterdiğini etiketlemeye yardımcı olur; bu derste yeni model ve çalışma zamanı deneyi yoktur.

## Çözümlü alıştırmalar

1. **Tahmin:** Temizleyici ile browser aynı ağacı oluşturuyorsa kullanıcı yüklemelerinin de güvenilir olduğu sonucu çıkar mı?
2. **Hata bulma:** “Attachment olarak indirildi; hiçbir alt kaynak tüketicisi bunu kullanamaz” raporunu hangi iki gözlem eksik bırakır?
3. **Tasarım:** Yalnız beş sabit ikona ihtiyaç duyan görüntüleyici için izin sözleşmesi ve üç negatif kontrol yaz.

<details><summary>Gerekçeli çözümler</summary>

1. Çıkmaz. Parser tutarlılığı temsil sorununa ilişkindir; dosyayı kimin değiştirebildiği ayrı güven kararıdır. Aynı origin içinde farklı sahiplik düzeyleri bulunabilir.
2. İncelenen tüketici türü ve gerçek etkisi eksiktir. Üst düzey indirme davranışı başka yükleme bağlamını temsil etmez; yalnız bir istek görülmesi de yürütme kanıtı değildir.
3. Kullanıcıdan serbest URL yerine beş tanımlı ikon kimliğinden biri alınır; uygulama kimliği değiştirilemeyen kendi kaynağına eşler. Bilinmeyen kimlik, kullanıcı yükleme yoluna işaret eden ad ve API desteği olmayan ortam negatif kontrollerdir. İzinli ikonun görüntülenmesi pozitif kontroldür. Amaç bütün SVG'yi genel amaçlı temizlemek değil, ürünün gerçekten ihtiyaç duyduğu dar işlevi uygulamaktır.

</details>

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/research/bypassing-firefoxs-html-sanitizer-api)
- [www.mozilla.org](https://www.mozilla.org/en-US/security/advisories/mfsa2022-24/)
- [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Sanitizer_API)
- [portswigger.net](https://portswigger.net/cms/images/91/4b/e6a7-article-firefox_html_sanitizer_blog_article.png)
