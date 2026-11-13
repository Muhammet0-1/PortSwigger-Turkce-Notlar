---
id: ps-b60
title: Payload processing sırasında ham değer ile taşınan değeri ayırmak
tur: ders
seviye: orta
on_kosullar:
- B59
- B33
- A31-01
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/processing
- https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-types
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community; belirtilen kayıt ve liste özellikleri Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B59](ps-b59.md), [B33](ps-b33.md), [A31-01](../academy/ps-a31-01.md)

**Seviye:** orta  
**Edition:** Professional ve Community; belirtilen kayıt ve liste özellikleri Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Payload processing sırasında ham değer ile taşınan değeri ayırmak

## Hedef ve ön koşul

[B59 - Payload üreticilerinde veri biçimini ve sonlu alanı korumak](ps-b59.md), [B33 - Decoder ile katman sırasını ve özgün baytları korumak](ps-b33.md) ve [A31-01 - Temsil Zincirinde Parser Sırası ve İş Değerini Korumak](../academy/ps-a31-01.md) sonrasında üreticinin çıkışından istek içindeki son temsile kadar bir dönüşüm defteri kur. Decoder'da çözme zinciri incelenmişti; burada aynı disiplin, otomatik istek üretilmeden önce uygulanan kurallar için kullanılır. Örnekler sentetik etiketlerdir; terminalde veya Burp'ta hedefe gönderilmez.

## İşlem sırası son değeri değiştirir

Payload processing kuralları sırayla çalışır; kuralı açıp kapatmak zinciri değiştirir. Prefix/suffix, match-replace, alt dizi, encoding ve hash gibi işlemler farklı roller taşır. Son seçili karakter URL encoding'i işleme kurallarından sonra uygulanır. [Sıra ve son encoding](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/processing#configuring-payload-encoding).

Kendi örneğimizde ham etiket `mavi koyu` olsun. Birinci kural boşluğu `_` yapıyor, ikinci `kart:` ön eki ekliyor, son taşıma adımı yalnız `:` karakterini `%3A` yapıyor. Defter şöyle görünür:

```text
ham:              mavi koyu
boşluk değişimi:   mavi_koyu
ön ek:            kart:mavi_koyu
taşıma encoding:  kart%3Amavi_koyu
```

Bu örnek evrensel URL encoder tanımı değildir; hangi karakterin seçildiğini açıkça belirten bir modeldir. Önce boşluğu URL biçimine çevirirsek daha sonraki boşluk değiştirme kuralı artık boşluk bulmaz. Sonuç okunabilir görünse de amaçlanan iş değerini taşımayabilir. Her adım için hem girdi hem çıktı yazmak, son satırdaki farkın nerede doğduğunu gösterir.

## Ham değere dönmek önceki işlemi geri almak değildir

Add raw payload ham üretici değerini mevcut işlenmiş değerin önüne veya sonuna ekleyebilir. Skip kuralı eşleşen payload'ı atlayabilir; Match/replace ifadesinin yerine konan metin literal davranır. [Kural türleri](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/processing#types-of-processing-rules). Aynı isimli regex işlevinin başka dillerdeki yakalama grubu davranışını buraya varsayarak taşımayız.

Özgün etiket `ab` önce büyük harfe dönüşüp `AB` olsun. Ham değeri sona eklemek `ABab` üretir; `ABAB` beklemek ham ile işlenmiş değeri karıştırır. Bu ayrım hash ve imza benzeri türetilmiş alanlarda daha önemlidir: hangi temsilin hash'lendiği değişirse çıktı değişir. Buradaki hash sözcüğü kimlik doğrulama veya güvenli imza üretildiği anlamına gelmez; yalnız girdi baytlarının sabit olması gerektiğini gösterir.

## Alanlar arası bağımlılık açıkça modellenir

Copy other payload başka bir payload değerini alıp kendi kurallarından geçirebilir. [Bağımlı payload](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-types#copy-other-payload). Bu, bağımsız iki listeyi çaprazlamaktan farklıdır. Bir alan diğerinden türetiliyorsa ilişkiyi ayrı satırlarda eşleştirmek yerine açık dönüşüm olarak göstermek yanlış çiftleri azaltır.

Kendi basit protokolümüz `etiket` ve `etiket_uzunlugu` alanlarını istesin. `mavi` ve `4` eşleşir; `sari` ve `5` eşleşmez. Bu sadece bir modeldir; Burp'un yerleşik bir uzunluk kuralı olduğu iddia edilmez. Amaç dönüşüm gereksinimini yazmaktır: uzunluk karakter sayısı mı UTF-8 baytı mı, ön ekten önce mi sonra mı ölçülür? `ş` örneğinde bu iki uzunluk ayrılır. Gereken işlem yoksa uygun yerel yardımcı veya açık fixture hazırlanır; yakın isimli bir seçeneği doğru kabul etmeyiz.

## Son değer kontrolü hipotezden önce gelir

Defterin üç sabit sütunu ham değer, kurallar sonrası değer ve istek içinde taşınan değerdir. Aynı görünen metnin iki kez encode edilmesiyle `%` işaretlerinin yeniden değişmesi, uygulamada farklı çözme derinliğine ihtiyaç doğurabilir. Dönüşüm başarısını yanıt uzunluğundan çıkarmak yerine önce beklenen son temsille karşılaştırırız. Doğru taşınan bir değerin sunucuda kabul edilmesi ise ayrı uygulama davranışıdır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Ham `ab`, üst harf `AB`, sona ham ekleme sonucu? `ABab`; ham girdi önceki işlemle değişmiş sayılmaz.
2. Hash girişini URL encoding öncesinden sonrasına taşıdın. Aynı değer beklenir mi? Baytlar değiştiyse genellikle hayır; beklenen sözleşme hangi temsili kullandığını belirtmeli.
3. `acik mavi` için boşluk→`_`, başa `x:`, seçili `:`→`%3A` zincirini yaz. `acik_mavi`→`x:acik_mavi`→`x%3Aacik_mavi`. Her ara satır, sıradaki kuralın gerçek girdisidir.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Burp Intruder payload processing](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/processing)
- [Burp Intruder payload types](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-types)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/processing)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-types)
