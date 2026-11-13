---
id: ps-b68
title: Site map karşılaştırmasında istek eşlemesini işlev sözleşmesine bağlamak
tur: ders
seviye: orta
on_kosullar:
- B66
- B34
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/target/site-map/comparing
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community; açıkça belirtilen alt işlevler Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B66](ps-b66.md), [B34](ps-b34.md)

**Seviye:** orta  
**Edition:** Professional ve Community; açıkça belirtilen alt işlevler Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Site map karşılaştırmasında istek eşlemesini işlev sözleşmesine bağlamak

## Hedef ve ön koşul

[B66 - Site map kaydının kaynağını ve istenmişlik durumunu izlemek](ps-b66.md) ve [B34 - Comparer ile gözlenen farkı nedensel farktan ayırmak](ps-b34.md) sonrasında iki harita arasındaki hangi istek çiftlerinin karşılaştırılması gerektiğini gerekçelendir. Comparer iki seçilmiş mesajın farkını incelemişti; burada önce bütün harita içinden karşılaştırılacak çiftlerin seçimi söz konusudur. Genel compare işlevi iki edition'da belgelenir; kaydedilmiş Burp proje dosyasını kaynak olarak yükleme Professional etiketlidir. Ağ üzerinden yeniden isteme yapılmadı.

## Eşleme ölçütü hangi sorunun sorulduğunu belirler

Karşılaştırmada URL yolu zorunlu eşleme unsurudur. Method, query/body parametreleri ve header'lar ayrıca ayarlanabilir; parametrelerde yalnız isimlerle eşleme veya seçili parametreleri yok sayma seçenekleri vardır. [Request matching](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/comparing#request-matching).

Kendi örneğimizde iki istek şöyle olsun:

```text
GET /kart?id=41
GET /kart?id=73
```

Yalnız parametre adlarını eşlemek, iki isteği aynı işlevin farklı nesne örnekleri olarak karşılaştırmak için anlamlı olabilir. Fakat burada nesne sahipliğini incelediğimizi unutursak `id` farkını gürültü sayabiliriz. Eşleme, farklılığı gizlemek için değil doğru çiftleri kurmak için seçilir. Her çiftin iki ham isteği saklanmalıdır.

## Aynı parametre adı aynı uygulama işlemi değildir

Özgün ikinci örnekte `action=preview` ile `action=publish` aynı ad kümesini taşır. Yalnız isimlerle eşlenince farklı işlemler aynı çift haline gelebilir. Burada action değerinin korunması gerekir. Aynı şekilde GET `/ayar` görüntüleme, POST `/ayar` güncelleme olabilir; method'u yok saymak yanıt farkını rol farkı sanmaya yol açar.

Sentetik sözleşmemizde `view` ve `export` işlemlerinin ikisi de `id` alır, fakat biri HTML özet, diğeri dosya üretir. Yanıtların farklı uzunlukta olması beklenir. Bu çifti yanlış kurup güvenlik yorumuna geçmek, karşılaştırma motoru doğru çalışsa bile yanlış soruyu yanıtlar. İstek eşlemesini test eden fixture, eşleşmesi gereken iki örneğin yanında özellikle eşleşmemesi gereken bir işlev çifti içermelidir.

## Header'lar gürültü de işlev girdisi de olabilir

Bütün header'ları eşleme koşuluna katmak User-Agent gibi değişiklikler nedeniyle anlamlı çiftleri ayırabilir. Buna karşılık uygulamanın işlev seçimini etkileyen özel header'ı dışlamak farklı işlemleri birleştirebilir. Bu seçim header adının genel ününe göre değil uygulamanın sözleşmesine göre yapılır. Bilinmeyen alanı aceleyle yok saymak yerine önce hangi davranışın ona bağlı olduğu kaydedilir.

Kendi modelimizde `X-View: compact` ve `X-View: full` görünüm seçsin. Yanıt farkının hesap rolünden mi görünümden mi kaynaklandığını anlamak için bu değer sabitlenir veya ayrı çiftler kurulur. `X-Trace` yalnız iz kimliği taşıyorsa eşlemeden çıkarılması açıklanabilir. Bunlar gerçek bir uygulama iddiası değil, iki farklı header rolünü görünür kılan modellerdir.

## Yanıt karşılaştırmasının normalizasyonu ikinci aşamadır

Eşleştikten sonra response header'ları, form değerleri, boşluk ve MIME seçimiyle karşılaştırma ayarlanabilir. Varsayılanlar bazı geçici değerlerin gürültüsünü azaltır. [Response comparison](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/comparing#response-comparison). Yanlış eşleştirilmiş iki isteği daha çok normalize etmek doğru karşılaştırmaya dönüştürmez.

Özgün yanıtlarımızda zaman damgası değişirken `owner=41` alanı aynı kalması gereken güvenlik bağlamını taşısın. Bütün sayıları temizlemek zaman gürültüsünü azaltır ama sahiplik farkını da yok edebilir. Bu yüzden normalizasyon kuralının hangi alanları değiştirdiği açık yazılır; ham yanıtın yerine geçirilmez. Dar bir alanı dışlamak ile benzer biçimdeki tüm veriyi dışlamak aynı değildir.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. `action=preview` ve `action=publish` yalnız isimlerle eşlenirse ne kaybolur? İşlem ayrımı; aynı parametre adları işlev eşitliğini göstermez.
2. GET ve POST aynı URL'de. Method'u yok saymak ne zaman yanlış olur? İşlevleri farklıysa; yanıt farkı yetki karşılaştırmasına yanlış yüklenir.
3. `id`, `action`, `trace` alanları için eşleme tablosu tasarla. Bu modelde action işlem olarak korunur; id nesne araştırmasının amacına göre açıkça değerlendirilir; trace yalnız geçici iz ise dışlanabilir. Kararı değerlerin anlamı belirler.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Comparing site maps](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/comparing)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/comparing)
