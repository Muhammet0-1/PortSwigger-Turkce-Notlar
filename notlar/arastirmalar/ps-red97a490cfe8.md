---
id: ps-red97a490cfe8
title: CSS koşullarında veri konumu seçici öznesi ve gözlem kanalı
tur: ders
seviye: ileri
on_kosullar:
- PF05
- PF06
- PF10
kaynaklar:
- https://portswigger.net/research/blind-css-exfiltration
- https://www.w3.org/TR/selectors-4/
- https://www.w3.org/TR/css-variables-1/
- https://www.w3.org/TR/CSP3/
- https://fetch.spec.whatwg.org/
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF05](../temeller/ps-pf05.md), [PF06](../temeller/ps-pf06.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** ileri  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# CSS koşullarında veri konumu seçici öznesi ve gözlem kanalı

## Araştırma katkısı ve okuma kapsamı

Gareth Heyes'in [Blind CSS Exfiltration: exfiltrate unknown web pages](https://portswigger.net/research/blind-css-exfiltration) yazısı 5 Aralık 2023 15:37 UTC'de yayımlandı, 11 Temmuz 2024 10:09 UTC'de güncellendi. Katkısı, attribute seçicilerinin ürettiği koşullu bilgiyi `:has`, custom properties ve kaynak yükleme davranışıyla birleştirerek bilinmeyen sayfa yapısını araştırmasıdır. Script'in çalışmaması, style etkisinin yalnız görünümle sınırlı kaldığını garanti etmez.

HTML metni tamamen okundu; animasyon, CSS Cafe sunumu, slaytlar, depo ve demo çalıştırılmadı. Animasyonun hızlandırıldığı kaynakta ayrıca belirtilir; bunu gerçek ölçüm süresi saymıyoruz. Kaynak **kısmen okundu**, ders **açıklama amaçlıdır**. Dış veri toplama adresi, CSS callback veya exfiltration sunucusu oluşturulmadı. Aşağıdaki karşı örnekler yalnız sentetik renk/etiket değerleriyle akıl yürütme içindir.

## Stil kabulü veri okunabilirliği değildir

Kaynağın başlangıç senaryosunda HTML/style enjeksiyonu mümkünken JavaScript çalıştırılması CSP veya sanitizer nedeniyle durur. Üç ön koşul ayrı incelenmelidir: güvenilmeyen style gerçekten belgeye uygulanıyor mu; seçiciyle sorgulanabilir veri aynı DOM bağlamında bulunuyor mu; koşullu dış kaynak yüklemesine politika ve ağ koşulları izin veriyor mu? İlkine ilişkin bir import gözlemi diğer ikisini otomatik kanıtlamaz.

Özgün modelde sayfa sentetik `etiket=Mavi` değerini attribute olarak taşısın. CSS'in bu attribute'a uyan bir kuralı etkinleştirmesi, seçici koşulunun doğru olduğunu gösterebilir. Kullanıcının ekrana yazdığı canlı property değeri attribute'a yansımıyorsa aynı seçici o yeni değeri okumaz. `textarea` iç metni, input `value` property’si ve HTML attribute değeri tek veri deposu değildir. Kaynak da bütün DOM metnini keyfi okuyabilen bir dil göstermez; belirli isim/değer/action/href attribute'larına odaklanır.

“Blind” burada sayfa yapısının araştırmacıya doğrudan görünmemesini anlatır. Hiç bilgi yok anlamına gelmez: koşullu kaynak istekleri ayrı bir gözlem kanalıdır. Bir istek geldiğinde hangi belge, kural ve sentetik koşul tarafından üretildiği ilişkilendirilmediyse crawler, ön yükleme veya başka süreç açıklaması elenmiş olmaz.

## Attribute seçicisi ve koşullu sunum

Eşitlik, başlangıç, bitiş ve alt dize eşleşmeleri farklı sorular sorar. Özgün bir sınıf alıştırmasında `data-label` değeri Mavi veya Yeşil olan iki öğe düşünülür. “M ile başlıyor mu?” koşulu yalnız bir küme üyeliği cevabı üretir; bütün değeri tek adımda okumuş olmaz. Büyük/küçük harf davranışı da attribute ve seçici bayraklarına göre belirlenir, görsel benzerlikten çıkarılmaz.

Kaynak, eşleşmeyi custom property üzerinden başka bir stil değerine taşır. Bir değişken tanımlanmadığında geçerli fallback verilmezse bütün tüketici bildirimi hesaplama aşamasında geçersiz olabilir. [CSS Variables var() bölümü](https://www.w3.org/TR/css-variables-1/#using-variables) bu yerine koyma ve fallback ayrımını tanımlar. Fallback, tanımlı ama yanlış türdeki her değeri otomatik düzeltmez; örneğin tüketici renk beklerken başka gramerde bir değer gelmesi ayrı sorundur.

Güvenli öğretim tasarımında koşulun sonucu yalnız görünür bir renk/işaret olarak düşünülür. Kaynak yükleme etkisini incelemek gerekirse bu ikinci bir deneydir; basit renk değişimi dışa veri çıktığını kanıtlamaz. Bu partide ikisi de çalıştırılmadı.

## Has seçicisinin bağlandığı öğe

`:has` dıştaki öğeyi, ona göre değerlendirilen ilişki koşuluna göre seçer. Bu yalnız “çocuk var mı?” ile sınırlı değildir; kullanılan relative selector kardeş ilişkisi de sorabilir. Kaynakta görünmeyen input'un koşulu, boyanabilen bir üst öğeye taşınır; böylece gizli input'un kendisine background yükletme gereği azalır. [Selectors Level 4 §4.5](https://www.w3.org/TR/selectors-4/#relational)

Özgün örnekte bir kutuda “Mavi” etiketli alt öğe olsun. Kutunun eşleşmesi, işaretin o kutudaki bir alt öğede bulunduğunu söyler; alt öğenin tekil kimliğini veya diğer kutuların durumunu söylemez. Gerçek DOM, shadow sınırları ve seçicinin root'u belirlenmeden “bütün sayfadaki her şeyi kapsar” sonucu çıkmaz.

Kaynak html öğesini ortak taşıyıcı seçer. Bunun nedeni tek bir bilinen üst öğeye kural bağlamak ve sayfa yapısı hakkındaki varsayımları azaltmaktır. Fakat “hiçbir site html background kullanmaz” güvenlik garantisi değildir. Cascade, öncelik, katmanlar ve son uygulanmış değer gözlemi etkileyebilir. Araştırmanın pratik seçimi, evrensel platform kuralı olarak öğretilmemelidir.

## Not iç içeliği ve çoklu öğe yanılgısı

Bir değeri eledikten sonra diğer öğeye geçme fikri, aynı seçiciyle birden çok nesne eşleştiğinde önem kazanır. Ancak elemenin hangi özneye uygulandığı doğru okunmalıdır. `kutu:not(etiket)` biçimindeki bir koşul kutunun kendisinin etiket olmamasını sınar; kutunun içinde etiket bulunmadığını söylemez. [Selectors §4.3](https://www.w3.org/TR/selectors-4/#negation) bunu aynı öğe üzerinde tanımlar.

Kaynağın `:has` sonrasında, html öznesine doğrudan input koşullu `:not` bağladığı kısa örnek bu nedenle açıklamadaki “önceden bulunan input'u eleme” işini tek başına göstermez. Bu çıkarım seçici semantiğinden yapılmıştır; burada browser repro veya depo kodu incelemesi yapılmadı. Depodaki gerçek üretici de aynı hatayı içeriyor diye genellemiyoruz.

Özgün kâğıt görevi üç durumu ayırır: kutuda hiç Mavi yok; yalnız Mavi var; Mavi ve Yeşil birlikte var. “Mavi içermeyen kutu” ile “Mavi olmayan en az bir öğe içeren kutu” son durumda farklı sonuç verir. Böyle bir karşı örnek, çalışan görünen büyük bir gösterimden daha net biçimde seçicinin anlamını sınar.

## Cascade çoklu background ve bitiş koşulu

Aynı property'ye çok sayıda kural yazmak, otomatik olarak aynı sayıda etkili değer oluşturmaz. Cascade kazanan bildirimi belirler. Araştırma, birden çok custom property'nin tek bir çoklu background değerinde kullanılmasıyla ayrı koşulları korumayı hedefler. Tanımsız değişkenlerin fallback'i, tüm birleşik bildirimin geçersizleşmemesi için önemlidir.

“Sınırsız istek” başlığı gerçek kaynak sınırının yokluğu anlamına gelmez. Tarayıcı, cache, ağ, CSS boyutu, zaman ve uygulama politikası sınırlıdır. Birden çok koşul aynı değeri veya aynı kaynak adresini üretirse gözlem sayısı koşul sayısından farklı olabilir. Sonuç miktarını ağ istek sayısıyla bire bir eşitlemek doğru değildir.

Import zincirleme bölümünde sonraki stil parçasını önceki gözleme göre oluşturma ve yanıtı bekletme anlatılır. Bu, sıradan statik CSS'ten farklı bir zamanlama/geri besleme düzenidir. Makale bilinmeyen öğe sayısı nedeniyle sayaç yerine zaman aşımı kullanır. Zaman aşımı “iş bitti” kanıtı değildir; sadece seçilmiş gözlem süresinde başka sonuç alınmadığını söyler. Düşük bağlantı limiti veya engellenmiş bir import da aynı sessizliği yaratabilir. Bu yöntem burada uygulanmadı.

## Araç gösterimi ve protokol iddiası

Putting it all together, Using the exfiltrator ve Displaying the results bölümleri araştırma aracının nasıl birleştirildiğini ve çıktıyı console/CSS ile sunduğunu açıklar. Bu ders aracı kurmadı; kaynak dosya adı veya varsayılan portu görmek kurulu sürüm doğrulaması değildir. Demo'nun IP başına oturum kısıtı da kamu sunucusunun bir kullanım koşuludur; eğitim okuması ona test trafiği gönderme yetkisi oluşturmaz.

Kaynakta HTTP/2 sunucu önerisinin yanında “farklı protokoller preflight oluşturur” ifadesi bulunur. Bunu genel Fetch kuralı olarak taşımıyoruz. HTTP/1.1 ve HTTP/2 ayrımı tek başına CORS preflight nedeni değildir; request mode, yöntem/header koşulları ve diğer platform politikaları ayrılır. HTTP/HTTPS karışımı ise ayrıca mixed-content gibi bir sınır olabilir. [CORS dersi](../academy/ps-a17-01.md) ilgili ayrımı tamamlar. Bu araştırma aracının kendi ortamdaki ağ davranışı ayrıca test edilmeden kesinleştirilemez.

## Savunma iki ayrı izin kanalını kapatmalı

Uygulama güvenilmeyen markup'a style veya style üreten girişler veriyorsa hangi veriyle aynı belgeyi paylaştığını değerlendirmelidir. Hassas değeri CSS tarafından sorgulanabilir attribute'ta tutmamak bazı zincirleri azaltır; fakat bu tek başına tüm CSS yan kanallarını çözen evrensel öneri değildir. Asıl karar güvenilmeyen stilin belgeyi etkilemesine gerek olup olmadığıdır.

CSP'de style yükleme/uygulama ve image yükleme farklı direktiflerle kontrol edilir. Script'i engellemek, bu iki kanalı kendiliğinden kapatmaz. [CSP3 style-src](https://www.w3.org/TR/CSP3/#directive-style-src) ve [img-src](https://www.w3.org/TR/CSP3/#directive-img-src) ilgili kaynak türlerini ayırır. Politika enforce mu report-only mi, fallback direktifleri ve izin verilen aynı-origin kaynakların davranışı ayrıca düşünülmelidir. Dar politika bir katmandır; DOM sanitization ve veri yerleşimiyle birlikte değerlendirilir.

Regresyon tasarımında normal görünüm korunmalı; güvenilmeyen style reddi açık olmalı; yalnız sentetik etiket taşıyan bir belge üzerinde eşleşen ve eşleşmeyen koşullar ayrı kontrol edilmeli; dış kaynak yolu kapalıyken sonuç alınmaması “attribute yok” diye yorumlanmamalıdır. Bu beklentiler çalışma planıdır, yürütülmüş test kaydı değildir.

## Çözümlü alıştırmalar

**Kolay:** Input'un ekrandaki değeri değişti. Attribute seçicisinin otomatik olarak yeni değeri göreceğini neden söyleyemeyiz?

> **Success:** Çözüm
> Canlı property ile HTML attribute aynı veri değildir. Uygulama attribute'u da güncellemiyorsa seçici eski attribute'a göre davranabilir. Önce sorgulanan veri konumu belirlenir.

**Orta:** Kutuda hem Mavi hem Yeşil var. “Mavi içermeyen kutu” ile “Mavi olmayan öğe içeren kutu” aynı mı?

> **Success:** Çözüm
> Hayır. İlk koşul yanlış, ikincisi doğrudur. Negation'ın iç/dış yerleşimi varlık ile yokluk sorusunu değiştirir. Bu, kaynak örneğini kör kopyalamadan semantiği kontrol etme alıştırmasıdır.

**Zor:** Hiç dış istek gözlenmedi. Üç alternatif açıklama ve ayırıcı kontrol yaz.

> **Success:** Çözüm
> Style engellenmiş olabilir: önce sentetik görünüm kontrolü. Seçici eşleşmemiş olabilir: bilinen pozitif ve negatif etiket. Kaynak yükleme politikası/cache gözlemi etkilemiş olabilir: politika ve yerel olay kaydı. Hiçbiri tek başına bütün verinin güvende olduğunu veya yok olduğunu kanıtlamaz. Burada bu kontroller çalıştırılmadı.

## Katkı sahipliği ve devam

Makale import zincirlemede d0nut ve Pepe Vila çalışmalarını, araç temelinde Pepe'nin script'ini anar; bu eserler PortSwigger tarafından yazılmış veya burada okunmuş sayılmaz. [AP09](../uygulamalar/ps-ap09.md) hipotez/karşı örnek düzenini öğretir; mevcut modeller CSS engine doğrulaması değildir. Kullanıcı ve Academy ilerlemesi bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/research/blind-css-exfiltration)
- [www.w3.org](https://www.w3.org/TR/selectors-4/)
- [www.w3.org](https://www.w3.org/TR/css-variables-1/)
- [www.w3.org](https://www.w3.org/TR/CSP3/)
- [fetch.spec.whatwg.org](https://fetch.spec.whatwg.org/)
