---
id: ps-rdfe7322c309b
title: curl dışa aktarımında argv veri ve dosya yönergesi sınırı
tur: ders
seviye: ileri
on_kosullar:
- PF01
- PF02
- PF07
- PF10
kaynaklar:
- https://portswigger.net/research/the-curl-quirk-that-exposed-burp-suite-amp-google-chrome
- https://curl.se/docs/manpage.html
- https://curl.se/libcurl/c/CURLOPT_POSTFIELDS.html
- https://curl.se/libcurl/c/CURLOPT_POSTFIELDSIZE.html
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](../temeller/ps-pf01.md), [PF02](../temeller/ps-pf02.md), [PF07](../temeller/ps-pf07.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** ileri  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# curl dışa aktarımında argv veri ve dosya yönergesi sınırı

## Kaynak katkısı ve tarihsel sınır

James Kettle'ın **The curl quirk that exposed Burp Suite & Google Chrome** yazısı 28 Mart 2023, 13:13 UTC yayın ve güncelleme zamanını gösterir. Bulgunun bildireni Paul Mutton'dır; Kettle yazıyı hazırlayan kişidir. Özgün katkı, shell kaçışları doğru yapıldığında bile çağrılan programın bir argüman değerini başka bir dilde yorumlayabileceğini göstermesidir. Makale Burp'un düzeltmesini **2020.5.1** sürümüne bağlar; yayın yılı düzeltme yılı değildir. Chrome ayrıntısına verilen commit bu derste okunmadı; güncel Chrome veya Burp üzerinde açık bulunduğu söylenmez. [Birincil araştırma](https://portswigger.net/research/the-curl-quirk-that-exposed-burp-suite-amp-google-chrome)

HTML metni bütünüyle okundu. Teknik olmayan kapak çizimi ve profil resmi öğretim dışında; bağımsız teknik diyagram yok. Bağlı commit, ayrı araştırmalar ve program sayfası bu okumaya dahil değil. curl komutu çalıştırılmadı; dosya okunmadı, istek gönderilmedi. Ders **açıklama amaçlıdır**.

## Üç yorumlayıcı ve bir veri sözleşmesi

Bir “isteği komut olarak kopyala” özelliğinin hedefi, eldeki HTTP gövdesini aynı baytlarla yeniden ifade etmektir. Bunun için üç ayrı sözleşme gerekir: kabuk argüman sınırlarını korur; komut satırı ayrıştırıcısı doğru seçenekleri seçer; seçeneğin kendi veri dili gövdeyi yönergeye dönüştürmez. İlk iki sözleşmenin sağlanması üçüncüyü kanıtlamaz.

Özgün kâğıt örneğimizde kullanıcıya ait gövde `@fixture.txt` metnidir. Gövdenin anlamı on iki ASCII karakterlik bu metindir; yerel bir dosyaya başvuru değildir. Üretici bunu tek argüman halinde aktarabilir ve shell hiçbir ek komut üretmeyebilir. Yine de tüketici bu argümanı “dosya kaynağı” olarak tanımlıyorsa beklenen veri kaybolur. Bu, yeni shell token enjeksiyonundan farklı bir veri/yönerge karışmasıdır. Örnekteki dosya adı yalnız sentetik etikettir; dosyanın varlığı varsayılmaz ve hiçbir şey çalıştırılmaz.

Tehlikeli olan `@` karakterinin kendisi değildir. Bir e-posta metninin ortasında aynı karakter bulunabilir. Güven sınırı, uygulamanın **bellekteki veri** olarak yetkilendirdiği değerin downstream program tarafından **kaynak seçimi** olarak yorumlanmasıdır. Gövdeyi farklı bir arayüzle aktarmak bu anlam değişimini ortadan kaldırabilir; karakteri her yerde silmek veriyi bozar.

## Seçenek değerinin ayrı dili

curl belgesi, `--data-binary` değerinin başındaki `@` işaretini dosya girdisi; `@-` değerini standart girdi seçimi olarak tanımlar. `--data-raw` aynı özel `@` yorumunu uygulamaz. `--header` da argümanın `@filename` biçimini dosyadan header yükleme için kabul eder. Dolayısıyla gövde ve header ayrı kabul sözleşmeleri gerektirir. [curl seçenek belgeleri](https://curl.se/docs/manpage.html#--data-binary)

Makalenin tarihsel düzeltmesi, gövde `@` ile başladığında `--data-raw` seçimine geçmektir. Bundan “bütün binary içerikleri her işletim sistemi shell'inde sorunsuz aktarır” sonucu çıkmaz. NUL içeren veri, komut uzunluğu, karakter kodlaması, satır sonları ve gövde uzunluğu ayrı uyumluluk alanlarıdır. Böyle bir dışa aktarıcı ya kabul ettiği veri dilini açıkça sınırlar ya da bayt dizisini taşıyabilen bir veri kanalı kullanır. Bu geniş tasarım sonucu bize ait bir genellemedir; araştırmada tüm bu sınırların test edildiği iddiası değildir.

`--` ayıracını eklemek de seçenek değerinin iç dilini değiştirmez. Bir parametrenin yeni seçenek sanılmasını önleyen yöntem, mevcut seçeneğin dosya veya şablon yorumunu kendiliğinden kaldırmaz. Aynı nedenle yalnız “shell=False kullandık” ifadesi bu hata sınıfını kapatmış sayılmaz.

## Etki hangi yetkiden doğar

Makaledeki Burp senaryosu bir kullanıcı etkileşimi zincirine bağlıdır: dış içerikten bir istek oluşur, kullanıcı bunu komut olarak kopyalar ve çalıştırır. Otomatik sunucu entegrasyonunda aynı yorum, servisin dosya erişim yetkisi altında gerçekleşebilir. İkisinin aktörü, ön koşulu ve maruz kalan dosya alanı farklıdır. Kaynak bir curl özelliğini belgelenmiş davranış olarak ele alır; bu nedenle hatanın sahibi çoğunlukla yanlış arayüz varsayımı yapan üreticidir.

Yalnız komutta `@` görülmesi veri sızıntısı kanıtlamaz. Değerin doğru seçeneğe ulaşması, ilgili arayüzde özel yorumlanması, dosyanın erişilebilir olması ve verinin yetkisiz bir bağlama taşınması ayrı sorulardır. Dosya bulunamadı hatası “hiç risk yok” sonucu da vermez: yanlış kaynak seçimi gerçekleşmiş, yalnız o kaynak mevcut olmamış olabilir. Eğitim raporunda gözlenen katman ve ulaşılmayan etki birlikte yazılır.

## Güvenli arayüz ve yaşam süresi

Özgün tasarım tercihimiz, komut metni üretmeden önce `BodyBytes`, `HeaderPairs` ve `Destination` alanlarını ayrı nesneler olarak tutmaktır. Kullanıcı gövdesi için dosya yolu alanı hiç açılmaz. CLI zorunluysa veri, uygulamanın kontrolündeki sabit veri kanalından beslenebilir; bu kanalın kapatılması, hata ve iptal davranışı ayrıca tasarlanır. Kullanıcı metni bir dosya seçicisine yapıştırılmaz.

Doğrudan libcurl kullanan uygulamada `CURLOPT_POSTFIELDS` bir bellek tamponu alır; CLI'nin baştaki `@` dosya seçimi bu arayüzün veri sözleşmesi değildir. Ancak tampon varsayılan olarak kopyalanmaz; transfer bitene kadar ömrü korunmalıdır. Boyut belirtilmediğinde NUL sonlandırma önem kazanır; binary veri için doğru uzunluk verilmeli ve bu uzunluk ayrılan tamponu aşmamalıdır. “Daha güvenli API” yeni yaşam süresi hatalarını imkânsız yapmaz. [POSTFIELDS](https://curl.se/libcurl/c/CURLOPT_POSTFIELDS.html), [POSTFIELDSIZE](https://curl.se/libcurl/c/CURLOPT_POSTFIELDSIZE.html)

Bu öneri belirli bir C/C++ uygulamasının incelendiği anlamına gelmez. API tercihini kullanıcı arayüzündeki güven kararıyla bağlayan bir tasarım gerekçesidir. Header doğrulama, URL politikası, redirect ve secret loglama ayrı sınırlar olarak kalır.

## Kontrollü regresyon tasarımı

Çalıştırılmamış yerel test tasarımı şu ayrımı korur: üreticiye verilen gövde ile taşıma katmanına teslim edilen gövde byte-for-byte aynı olmalı; dosya açma bağımlılığı çağrılmamalıdır. Saf bir sahte taşıyıcı, gönderilen baytları ve dosya sağlayıcısına çağrı sayısını kaydedebilir. Bu test shell başlatmadan veri sözleşmesini denetler. Gerçek curl entegrasyonu ayrıca yapılmadıkça sonuç ona aktarılmaz.

| Girdi ailesi | Beklenen sözleşme | Yakalanan hata |
|---|---|---|
| Sıradan kısa metin | Aynı baytlar | İstenmeyen encoding/dönüşüm |
| Başında `@` olan sentetik metin | Aynı metin, dosya açma yok | Veri yerine kaynak seçimi |
| Ortasında `@` olan metin | Aynı metin | Aşırı karakter engelleme |
| Boş gövde | Sıfır bayt, açık yöntem kararı | Boş değer ile verilmemiş alanı karıştırma |
| Satır sonu/NUL içeren baytlar | Destekleniyorsa aynı baytlar; değilse açık ret | Sessiz kesilme veya bozulma |

## Çözümlü alıştırmalar

**Kolay — Tahmin:** Gövde tek argv elemanına dönüştü. Bu, dosya okuma ihtimalini kaldırır mı?

> **Success:** Gerekçeli çözüm
> Hayır. argv sınırı korunmuş olabilir; seçeneğin içindeki veri dili hâlâ kaynak seçebilir. Kabuk ayrıştırması ile tüketici semantiği ayrı doğrulanır.

**Orta — Hata bul:** Geliştirici her `@` karakterini sildi. Test yalnız sıradan form verisi kullanınca geçti. İki eksik kabul ölçütünü yaz.

> **Success:** Gerekçeli çözüm
> Geçerli veri aynen korunmalı ve gövde hiçbir dosya kaynağı seçmemelidir. Silme ilkini bozar, tek test ikincisini zorlamaz. Başta/ortada `@` ve sahte dosya sağlayıcısının sıfır çağrısı ayrı kontrol olur.

**Zor — Tasarım:** libcurl geçişinde gövde tamponu fonksiyon dönüşünde serbest bırakılıyor; transfer daha sonra başlıyor. Veri/yönerge hatası düzeldi diye tasarım kabul edilir mi?

> **Success:** Gerekçeli çözüm
> Hayır. Dosya yorumunun kaldırılması bellek ömrü sözleşmesini sağlamaz. Tampon transfer tamamlanana kadar sahiplenilmeli ya da açık kopyalama arayüzü seçilmelidir; uzunluk da aynı tamponla bağlı tutulur. Her düzeltme kendi yeni kabul ölçütleriyle değerlendirilir.

## Aktarım ve kapsam

[AP09 - Araştırmadan yerel modele hipotez düzeltme ve regresyon](../uygulamalar/ps-ap09.md) veri/yapı sınırının hipotez ve regresyonla ele alınmasını öğretir; mevcut modeller curl çalıştırmaz. Bu dersteki tasarım tablosu da test sonucu değildir. Kullanıcı öğrenme ve Academy hesap durumu bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/research/the-curl-quirk-that-exposed-burp-suite-amp-google-chrome)
- [curl.se](https://curl.se/docs/manpage.html)
- [curl.se](https://curl.se/libcurl/c/CURLOPT_POSTFIELDS.html)
- [curl.se](https://curl.se/libcurl/c/CURLOPT_POSTFIELDSIZE.html)
