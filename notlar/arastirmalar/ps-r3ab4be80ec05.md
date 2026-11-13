---
id: ps-r3ab4be80ec05
title: PDF form değeri appearance ve onaylanan temsilin bütünlüğü
tur: ders
seviye: ileri
on_kosullar:
- PF02
- PF05
- PF10
kaynaklar:
- https://portswigger.net/research/fickle-pdfs-exploiting-browser-rendering-discrepancies
- https://pdfbox.apache.org/docs/2.0.13/javadocs/org/apache/pdfbox/pdmodel/interactive/form/PDTextField.html
- https://pdfbox.apache.org/docs/2.0.13/javadocs/org/apache/pdfbox/pdmodel/interactive/form/PDAcroForm.html
- https://portswigger.net/cms/images/f6/25/fd81-article-safarikoboldpdf.png
- https://portswigger.net/cms/images/1c/38/a311-article-chromekoboldpdf.png
- https://portswigger.net/cms/images/3e/db/de15-article-firefoxkoboldpdf.png
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF02](../temeller/ps-pf02.md), [PF05](../temeller/ps-pf05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** ileri  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# PDF form değeri appearance ve onaylanan temsilin bütünlüğü

## Araştırma katkısı ve kanıt sınırı

Zakhar Fedotkin'in **Fickle PDFs: exploiting browser rendering discrepancies** yazısı 9 Temmuz 2024, 12:51 UTC'de yayımlandı; 15 Temmuz 2024, 09:02 UTC güncellemesi var. İlham kaynağı olarak Konstantin Weddige'nin *Kobold Letters* yazısını belirtir; bu önceki katkı PortSwigger'a mal edilmez. Araştırmanın konusu, aynı PDF dosyasındaki form değeri ve widget görünümünün farklı okuyucularda farklı sunulabilmesidir. [Birincil makale](https://portswigger.net/research/fickle-pdfs-exploiting-browser-rendering-discrepancies)

HTML metni ve üç statik ekran görüntüsü doğrudan okundu. Bağlı PDF dosyası indirilmedi/açılmadı, Java deposu incelenmedi veya çalıştırılmadı; GIF animasyonu izlenmedi. Dolayısıyla kaynak **kısmen okundu** durumundadır. Bu ders sahte fatura üreten kod içermez ve tarayıcı davranışını yeniden üretmez; **açıklama amaçlıdır**.

## Dosya bütünlüğü ile aynı anlam ayrı hedeflerdir

Dosyanın byte hash'i değişmemiş olsa bile onu yorumlayan iki sistem aynı insan anlamını üretmeyebilir. Bir kontrol metin çıkarır; başka bir kontrol sayfayı çizer; üçüncüsü form alanlarını okur. Bu üç çıktının kaynağı aynı dosya olabilir fakat kullandıkları temsil aynı değildir. Buradaki güven sorusu yalnız “dosya yolda değişti mi?” değildir; karar veren kişi ile işlemi yapan sistem aynı onaylanmış değeri mi kullandı?

Özgün kâğıt modelimizde yapılandırılmış teklif tutarı `120`, görünüm katmanındaki çizilmiş tutar `480` olsun. Bir onay akışı yalnız ilkini, ödeme ekranı yalnız ikincisini kullanırsa ortak dosya adı veya hash'i bu uyuşmazlığı gidermez. Bu rakamlar bize ait sentetik örnektir; yeni PDF hazırlanmadı. İçerik aynı kaldığı halde karar bağının farklı temsillere dağılması, semantik bir bütünlük sorusudur.

Bu düşünce yalnız PDF'ye özgü değildir: görüntü ile OCR metni, HTML ile erişilebilirlik ağacı, yapılandırılmış veri ile önizleme de ayrı tüketiciler olabilir. Yine de PDF'deki somut mekanizma her dosya türüne olduğu gibi aktarılmaz; her tüketicinin hangi katmanı kullandığı incelenir.

## Form değeri varsayılan değer ve appearance

Makale bir metin form alanını ve onun widget görünümünü farklı içerikle oluşturma fikrini anlatır. Alanın veri değeri ile sayfada çizilmesi için saklanan görünüm aynı nesne değildir. Görüntüleyici önceden hazırlanmış görünümü kullanabilir veya alan verisinden yeni görünüm oluşturabilir; etkileşimden sonra karar değişebilir. Buradaki açıklama okunan metnin mekanizma sentezidir, bağlı PDF'nin nesne yapısının bağımsız dökümü değildir.

Terminolojiye dikkat: makale anlatımında “default value” sözü geçse de gösterilen kısa kod `setValue` çağırır. PDFBox 2.0.13 resmî API'si `setValue` ile `setDefaultValue` yöntemlerini ayrı tanımlar. Bu nedenle ikisini tek değer gibi öğretmiyoruz. Ayrıca default **appearance**, default **value** ile aynı kavram değildir. Bu API belgesi tarihli bir sürüm belgesidir; makaledeki bağımlılığın sürümü veya güncel kurulum testi olarak sunulmaz. [PDTextField API](https://pdfbox.apache.org/docs/2.0.13/javadocs/org/apache/pdfbox/pdmodel/interactive/form/PDTextField.html)

`NeedAppearances` görünümü kimin üretmesinin beklendiğiyle ilgilidir. PDFBox belgesinde bunun doğru olması görüntüleyicinin widget görünümlerini kurması beklentisini anlatır; `refreshAppearances` görünüm akışlarını yenileyen ayrı yöntemdir. Bir bayrağın varlığı bütün okuyucuların aynı biçimde davrandığını kanıtlamaz. [PDAcroForm API](https://pdfbox.apache.org/docs/2.0.13/javadocs/org/apache/pdfbox/pdmodel/interactive/form/PDAcroForm.html)

## Üç ekranın doğrudan okuması

| Makalenin bağladığı görüntüleyici | Ekranda görülen birim/toplam tutar | Bu okumadan çıkarılamayan bilgi |
|---|---|---|
| Safari | £399 / £399 | Kurulu güncel Safari sürümünün sonucu |
| Chrome ve Drive önizleme başlığı altındaki tek görsel | £999 / £999 | İki ürün için ayrı bağımsız çalıştırma kanıtı |
| Firefox | £999 / £999 | Tüm etkileşimlerden sonraki görünüm |

[Safari görseli](https://portswigger.net/cms/images/f6/25/fd81-article-safarikoboldpdf.png), [Chrome/Drive bağlamındaki görsel](https://portswigger.net/cms/images/1c/38/a311-article-chromekoboldpdf.png), [Firefox görseli](https://portswigger.net/cms/images/3e/db/de15-article-firefoxkoboldpdf.png) doğrudan açıldı. Firefox ekranında satırın vurgulu görünmesi gözlenebilir; bu tek kareden hangi kullanıcı etkileşiminin gerçekleştiği çıkarılmaz. Ekranlarda tarayıcı sürümü ve işletim sistemi matrisi görünmüyor; etiketler makalenin çevre metninden geliyor. Dosyaların gerçekten aynı PDF hash'ine dayandığını yeniden doğrulamadık.

Bu ayrım görsel incelemenin değerini azaltmaz: metin çıkarıcısının kaçırdığı tutarların çizilmiş görünümde farklı olduğunu gerçekten gördük. Fakat ekran okumak, aynı PDF'yi üç okuyucuda açıp kontrollü deney yapmak değildir. Makalenin MacOS Preview ve ChatGPT hakkındaki iddiaları da 2024 kaynağının bildirimidir; bütün sürümler, modeller veya dosya işleme yolları için güncel ürün kuralına çevrilmez.

## Etkileşim ve çıkarım yolunu kaydetmek

Makale Chrome'da alanla etkileşimin görünümü değiştirebildiğini anlatır. Böyle bir incelemenin kabul ölçütü yalnız ilk açılış ekranı olamaz. Önce/sonra odak, metin seçimi, alan düzenleme, kaydetme ve yazdırma gibi aşamalar ayrı temsil üretebilir. Bu ders bunları uygulamadı; gelecekteki yerel kontrollü test için izlenecek durumları tanımlar.

Bir OCR veya yapay zekâ özeti tutarlılık oraklı olarak tek başına yeterli değildir. Hangi girdi yolunun kullanıldığını bilmek gerekir: raster görüntü, gömülü metin, form alanları veya bir dönüştürücünün çıktısı. Aynı model adı farklı dosya işleme ön adımlarında farklı kanıt görür. “Araç tutarı 120 okudu” sonucu, okuyucunun sayfada 480 görmeyeceğini göstermez. Bu, güncel bir model yeteneği iddiası değil; girdi kanalıyla sonuç arasındaki mantıksal sınırdır.

## Yanlış pozitifleri ve gerçek karar etkisini ayırmak

Font bulunmaması, para birimi biçimi, zoom veya kırpılma da görüntü farkı yaratabilir. İki ekranın farklı görünmesi ancak anlamlı alanlar karşılaştırıldığında karar uyuşmazlığına dönüşür. Kontrol şemasında dosya hash'i, alan adı, veri değeri, görünen değer, görüntüleyici/sürüm ve etkileşim aşaması ayrı tutulur. Metin çıkarma hatası, görünüm uyuşmazlığı ve finansal işlem üç farklı iddiadır.

Gerçek etki iddiasının minimumu, bir sürecin A değeriyle onaylayıp B değeriyle işlem yapmasıdır. Bunu tartışmak için gerçek ödeme veya gerçek kişinin faturasını kullanmak gerekmez; sentetik iş akışı kabul ölçütü yeterlidir. Bu notta böyle bir akış çalıştırılmadı. Kaynaktaki senaryo raporun olası motivasyonudur; kullanıcının sistemine ait kanıt değildir.

## Düzeltme neden yalnız flatten değildir

Özgün güvenli iş akışı önerimiz, onaylanan yapılandırılmış tutarı, para birimini ve kayıt sürümünü işlem nesnesine açıkça bağlamaktır. PDF önizleme yardımcı kanıttır; ödeme değerinin tek kaynağı olarak yeniden OCR'dan türetilmez. Uyumsuz form/görünüm farkı tespit edilirse otomatik işleme durur ve açık inceleme gerekir. Belgenin onay sonrası dönüştürülmesi, önceki onayın hangi temsile ait olduğunun yeniden değerlendirilmesini gerektirir.

Flatten işlemi sihirli bir doğruluk düzeltmesi değildir. Okunan PDFBox 2.0.13 belgesi, parametresiz `flatten` yönteminin mevcut görünümü sayfa içeriğine taşıdığını ve yeni görünüm üretmediğini belirtir; görünümü yenileme ayrı seçenektir. Yanlış görünümü kalıcılaştırmak, uyuşmazlığı gizleyebilir. Bu nedenle önce hangi değerin yetkili olduğuna karar verilir, sonra üretilen çıktının bu değeri gösterdiği doğrulanır. [Flatten ve appearance sözleşmesi](https://pdfbox.apache.org/docs/2.0.13/javadocs/org/apache/pdfbox/pdmodel/interactive/form/PDAcroForm.html#flatten--)

Tam düzeltme testinde düzgün ve uyuşmaz sentetik belgeler birlikte gerekir. Her dosyayı reddeden çözüm güvenlik belirtisini kapatabilir ama işlevi yok eder. Yalnız bir okuyucuda güzel görünen çözüm ise diğer tüketicilerin anlamını kanıtlamaz. Desteklenen okuyucu ve dönüşüm zinciri açıkça sınırlandırılır; sürüm değişiminde temsil uyumu yeniden değerlendirilir.

## Çözümlü alıştırmalar

**Kolay — Tahmin:** İki çalışan aynı SHA256 değerini doğruladı. Ekranlarda aynı tutarı gördükleri kanıtlandı mı?

> **Success:** Gerekçeli çözüm
> Hayır. Hash aynı dosya baytlarına işaret eder; görüntüleyicilerin aynı katmanı veya etkileşim durumunu kullanmasını sağlamaz. Görünen ve yapılandırılmış alanlar ayrıca karşılaştırılmalıdır.

**Orta — Hata bul:** İncelemeci `setValue` çağrısını “varsayılan alan değerini atar” diye belgeledi. Hangi ayrımı kaybetti?

> **Success:** Gerekçeli çözüm
> API'de düz metin alan değeri ile `setDefaultValue` ayrı yöntemlerdir. Default appearance da çizim talimatlarına ilişkin başka bir kavramdır. Kaynak anlatımındaki gündelik kelime, API sözleşmesini değiştirmez.

**Zor — Tasarım:** Sistem uyumsuz belgeyi flatten edip onay işaretini koruyor. Onay ve çıktı arasındaki iki eksik bağı yaz.

> **Success:** Gerekçeli çözüm
> Yetkili değerin hangi kayıt/sürümden geldiği ve flatten sonrası görünümün o değere eşit olduğu açıkça bağlanmalıdır. Mevcut appearance yanlışsa onu sayfaya sabitlemek yanlış tutarı kalıcılaştırır. Çıktı değiştiğinde onaylanan temsilin geçerliliği ayrıca değerlendirilir; yalnız aynı dosya adını korumak yeterli değildir.

## İlgili ders ve kalan materyal

[AP09 - Araştırmadan yerel modele hipotez düzeltme ve regresyon](../uygulamalar/ps-ap09.md) temsil ile yetkili nesne arasındaki bağın dar modelle nasıl incelendiğini tamamlar. AP09 PDF parser'ı veya tarayıcı görüntüleyicisi değildir. GIF, bağlı PDF, kaynak depo ve Kobold Letters ayrı kuyrukta; kullanıcı öğrenme ve Academy hesap durumu bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/research/fickle-pdfs-exploiting-browser-rendering-discrepancies)
- [pdfbox.apache.org](https://pdfbox.apache.org/docs/2.0.13/javadocs/org/apache/pdfbox/pdmodel/interactive/form/PDTextField.html)
- [pdfbox.apache.org](https://pdfbox.apache.org/docs/2.0.13/javadocs/org/apache/pdfbox/pdmodel/interactive/form/PDAcroForm.html)
- [portswigger.net](https://portswigger.net/cms/images/f6/25/fd81-article-safarikoboldpdf.png)
- [portswigger.net](https://portswigger.net/cms/images/1c/38/a311-article-chromekoboldpdf.png)
- [portswigger.net](https://portswigger.net/cms/images/3e/db/de15-article-firefoxkoboldpdf.png)
