---
id: ps-rv07
title: API Keşfi Otomatik Eşitleme ve CI Artifactında Kapsamı Korumak
tur: ders
seviye: orta
on_kosullar:
- RV03
- B50
- B52
- B28
kaynaklar:
- https://portswigger.net/burp/releases/dast-2026-8
- https://portswigger.net/burp/releases/dast-2026-5
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: DAST 2026.5 Stable — 12 Mayıs; DAST 2026.8 Stable — 5 Ağustos 2026
edition: DAST; keşif/Cloud migration/CI koşulları ayrı
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [RV03](ps-rv03.md), [B50](../burp/ps-b50.md), [B52](../burp/ps-b52.md), [B28](../burp/ps-b28.md)

**Seviye:** orta  
**Edition:** DAST; keşif/Cloud migration/CI koşulları ayrı  
**Ürün sürümü:** DAST 2026.5 Stable — 12 Mayıs; DAST 2026.8 Stable — 5 Ağustos 2026  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# API Keşfi Otomatik Eşitleme ve CI Artifactında Kapsamı Korumak

## Hedef ve ön koşul

[DAST Sürümünde API Tanımı Auth Desteği ve Tarama Kapsamı](ps-rv03.md) import edilen bir API tanımı ile gerçekten etkin endpointleri ayırır. Bu ders daha eski iki geçişi bağlar: DAST 2026.5'te API keşfi ve HTTP yöntem seçimi, 2026.8'de kısmi tanım desteği ve CI login artifactı. [DAST site ağacında ayar mirası ve etkin yapılandırma](../burp/ps-b50.md) ayar mirasını, [DAST CI entegrasyonlarında çalışan konumu ve site kimliği](../burp/ps-b52.md) CI çalışma modelini açıklar. Bunlar ürün kurulum talimatı veya başlatılmış tarama değildir.

## Keşif bir katalog ilişkisi kurar

[DAST 2026.5](https://portswigger.net/burp/releases/dast-2026-5) 12 Mayıs Stable sürümü Azure API Management ve Google Apigee entegrasyonlarıyla bulunan APIlerin API Finderda incelenip siteye dönüştürülmesini duyurur. Bir kaynağın katalogda görünmesi, onun her ortamına erişim veya test izni vermez.

Özgün okul örneğinde aynı kitaplık API tanımının geliştirme ve hazırlık ortamı kopyaları olsun. Katalog adı benzer olsa da ortam kimliği, başlangıç adresi ve actor farklıdır. Defterde `keşfedilen tanım`, `incelenen sürüm`, `oluşturulan site`, `yetkili ortam` ayrı alanlardır. Kataloğun dolu olması, son iki alanın doğrulandığı anlamına gelmez. Bu çalışma bulut hesabına veya entegrasyon API'sine bağlanmadı.

## Otomatik eşitlemede yöntem seçimi bir politika girdisidir

Aynı release, auto-sync sırasında hangi HTTP yöntemlerinin otomatik etkinleşeceğinin seçilebilmesini ekler. Bu seçim her tanım değişikliğinde aynı endpoint listesinin kalacağını garanti etmez; yöntem politikası ile değişen operation kümesi farklı girdilerdir.

Özgün masa başı modelimizde tanım D1 iki GET ve bir POST operationı içeriyor; yöntem politikası yalnız GET seçiyor. D2'de üçüncü bir GET eklenirse seçilebilir alan büyür. Yeni POST eklenmesi ise aynı politikanın altında farklı sonuç verir. Bunlar ürünün her ayrıntısını taklit eden parser değil, kesişim düşüncesini öğreten küçük kümelerdir:

```text
Katalog operationları → biçim desteği → yöntem seçimi → site scope'u
                   her aşamadaki sayı ve neden ayrı kaydedilir
```

Yöntemin adı tek başına iş etkisinin yokluğunu kanıtlamaz. Bu yüzden “GET etkin” bilgisi gerçek hedefte her GETin yan etkisiz olduğunu söylemez. Tasarımda başlangıçtaki izinli işlev kümesi ile sync sonrasında seçilen kümenin farkı incelenir. Bu derste hiçbir yöntem çalıştırılmadı; sıralama ürünün kesin iç pipeline implementasyonu olarak sunulmuyor.

## Kısmi destek tüm tanımın işlendiği anlamına gelmez

[DAST 2026.8](https://portswigger.net/burp/releases/dast-2026-8) 5 Ağustos Stable kaydı, bazı desteklenmeyen operationlar içeren Postman/SOAP/GraphQL tanımlarının artık kısmen işlenebildiğini bildirir. Sonucun failed olmaması, atlanan operationların kapsandığı anlamına gelmez.

Özgün değerlendirmede D2 için sekiz operation görülsün: altısı biçim olarak destekleniyor, bunların dördü yöntem/scope seçiminde kalıyor. `Tanım kabul edildi` ifadesi sekizinin test edildiği iddiasına dönüşmez. Rapor tanım sürümünü, desteklenen alanı, etkin seçimi ve gözlenen çalışmayı ayrı gösterir. Sayaçlar arasındaki fark bir hata da olabilir, bilinçli politika da; nedenini belirtmeden hepsini başarıya toplama.

## Export ve API görünümü aynı etkin scope'u taşımalı

2026.5 Cloud migration exportunda Advanced scope mod ve kurallarının korunmasını, `site_tree` GraphQL sonucunda da doğru modun gösterilmesini düzeltir. Bu iki görünümün aynı ismi taşıması verinin taşındığını kendiliğinden ispatlamaz.

Özgün kayıt örneğinde taşıma öncesi site S, scope modu M ve kural kümesi K var. Sonraki görünümde yalnız S'nin adını bulmak yeterli değildir; M/K anlamı karşılaştırılır. “Export dosyası üretildi”, “dosya alındı” ve “etkin scope aynı” üç ayrı gözlemdir. Kuralın yalnız metinsel hashini eşitlemek, başka miras veya ortam girdileri varsa bütün davranışı eşitlemez. [DAST site ağacında ayar mirası ve etkin yapılandırma](../burp/ps-b50.md) bu ek koşulların neden önemli olduğunu açıklar.

## CI login artifactının yeri ile gizliliği ayrı

2026.8, kaydedilmiş login içeriğini `BURP_RECORDED_LOGIN_SCRIPTS` veya `recordedLoginScripts` ile inline sağlamayı ekler; dosyalı yol korunur. Yeni taşıma yolu, dosyayı repo dışında tutmayı kolaylaştırır. Bu beyan ortam değişkenindeki bütün içeriğin kendiliğinden gizli veya sızıntısız olduğu garantisi değildir.

Özgün modelde secret managerdaki login kaydını L-4, build kimliğini B-8 olarak adlandır. Kanıt defterinde gerçek içerik yerine referans sürümü, aktör rolü ve kullanım zamanı tutulur. Bir hata kaydına bütün environmentı basmak bu tasarımın dışında kalmalıdır. Aktarım başarılı olsa bile login akışının sonunda beklenen kullanıcı bağlamının oluşması ayrıca kontrol edilir; [Recorded login tekrarını ve başarısız authenticated kapsamı teşhis etmek](../burp/ps-b28.md) bu ayrımı açıklar. Burada secret alınmadı, environmenta yazılmadı veya login denenmedi.

## Alıştırmalar

> **Question:** 1. API Finderda üç tanım var; üçüne de tarama izni var mı?
> Keşif yalnız katalog gözlemidir. Ortam, sahiplik ve izin ayrı belirlenir; kullanıcı kapsamını genişletmez.

> **Question:** 2. Kısmi tanım artık failed değil; bütün operationlar kapsandı mı?
> Hayır. Desteklenen, seçilen ve gerçekten çalışılan kümeler ayrı kaydedilmelidir. Atlanan bölüm tamamlandı sayılmaz.

> **Question:** 3. Login kaydı environmenttan geldi; kanıta değerini koymalı mısın?
> Hayır. Sır yerine referans sürümü, aktör ve sonuç kaydı yeterlidir. Yeni aktarım yolu kayıtların gizliliğini otomatik garanti etmez.

## Kaynak ve doğrulama sınırı

30 Ekim 2026 tarihinde belirtilen kamu sürüm gövdeleri gerçekten okundu. Bağlı ürün belgeleri, Chromium notları, paketler ve kurulum dosyaları bu partide okunmuş/kurulmuş sayılmadı. Örnekler özgün masa başı modelleridir; ürün çıktısı veya çalıştırılmış regresyon testi değildir. Burp/DAST açılmadı, tarama veya login yapılmadı, yapılandırma değiştirilmedi. Kullanıcının kurulu sürümü, lisansı, hesabı ve öğrenme durumu bilinmiyor. Sayfanın anonim indirme arayüzü bu durumların kanıtı değildir.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-8)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-5)
