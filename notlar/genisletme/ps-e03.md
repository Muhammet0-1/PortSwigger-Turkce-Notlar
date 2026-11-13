---
id: ps-e03
title: Montoya başlangıcı Java hedefi ve extension yaşam döngüsü
tur: ders
seviye: orta
on_kosullar:
- E02
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/first-extension
- https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/set-up/manual-setup
- https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/loading-in-burp
- https://github.com/PortSwigger/burp-extensions-montoya-api
- https://central.sonatype.com/artifact/net.portswigger.burp.extensions/montoya-api/2026.7
- https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/extension/ExtensionUnloadingHandler.html
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; Montoya API referansı 2026.7
edition: Community / Professional; özelliğe göre kısıtlar metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [E02](ps-e02.md)

**Seviye:** orta  
**Edition:** Community / Professional; özelliğe göre kısıtlar metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; Montoya API referansı 2026.7  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Montoya başlangıcı Java hedefi ve extension yaşam döngüsü

## Hedef

[E02 - Bambda BCheck Java check ve extension arasında seçim yapmak](ps-e02.md) sonrasında kaynak kodu, API derleme bağımlılığı, bytecode hedefi ve Burp runtime'ını ayrı değişkenler olarak kaydet. Bu ders tam extension yolunun ön koşuludur. Java sınıf, interface, exception ve Swing EDT kavramlarına temel düzeyde aşinalık gerekir.

## Giriş noktası ve sahiplik

Bir extension `BurpExtension` uygular; `initialize(MontoyaApi)` yüklenirken kayıtlarını yapar. Suite tab kaydı UI bileşenini Burp'e verir. [İlk extension](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/first-extension). AP07'de adaptör yalnız isim, panel ve unload handler kaydını üstlenir; dönüşüm algoritması Montoya nesnesini almaz.

Özgün yaşam döngüsü modeli: oluştur → UI kaydı → kullanıcı işlemi → unload temizliği. “Yüklendi” mesajı her kullanıcı eyleminin doğru olduğunu göstermez. Tersi de geçerlidir: saf dönüşüm testi geçse bile Burp'ün arayüzü, seçili sürüm veya tema ile gerçek entegrasyon henüz doğrulanmamış olabilir.

## Derleyici sürümü ile hedef sürümü

Resmî setup belgesi Java 21 veya altını ister; Gradle için API'yi compileOnly gösterir. [Manual setup](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/set-up/manual-setup). AP07 yerel JDK 27 ile `--release 21` kullanır. Böylece yalnız dil sözdizimi değil hedef Java API yüzeyi de sınırlanır; sınıf dosyasında major 65 yerel testle kontrol edilir.

Özgün karşıörnek: kaynak Java 21'e uygun görünüyor, fakat varsayılan javac 27 ile daha yeni bytecode üretilmiş. “Kodda yeni özellik yok” uyumluluk kanıtı değildir. Başka karşıörnek: bytecode 21 olsa da yeni Montoya metodu eski Burp'te bulunmayabilir. Dil hedefi ile ürün API uyumluluğu ayrı koşullardır.

## Bağımlılık kimliğini sabitle

Bu çalışmada resmi repo ve Maven Central POM'u Montoya **2026.7** sürümünü gösteriyor. POM lisans adı **Burp Suite Professional Licence Agreement**; otomatik olarak MIT/Apache varsayılmadı. [Resmî depo](https://github.com/PortSwigger/burp-extensions-montoya-api) ve [POM kaydı](https://central.sonatype.com/artifact/net.portswigger.burp.extensions/montoya-api/2026.7).

Derleme girdisi SHA-256 ile sabitlendi; JAR kasa dışında tutuluyor. API sınıfları AP07 JAR'ına eklenmiyor; host tarafından sağlanıyor. Üçüncü taraf runtime kütüphanesi kullanılsaydı paketleme ayrı gerekirdi. [Loading guide](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/loading-in-burp). “Bütün dependency'leri fat JAR'a kat” alışkanlığı host API'sini de kopyalamak için iyi gerekçe değildir.

## UI thread ve unload sözleşmesi

AP07 Swing bileşenlerini EDT'de oluşturur; girdi sınırı işlerken ağır ağ veya disk işlemi yapmaz. Unload handler panelde tutulan metni temizler. Montoya unloading handler arayüzü kaynak/thread kapatmayı extension sorumluluğu olarak belirtir. [Unloading handler](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/extension/ExtensionUnloadingHandler.html).

Bu temizlik belleğin adli olarak sıfırlandığı iddiası değildir: Java String nesneleri böyle bir garanti vermez. Sözleşme görünür alanların boşaltılması ve yeni işlem düğmelerinin kapanmasıdır. Test de yalnız bu davranışı kontrol eder; kanıt sınırı uygulanan sözleşmeyle aynı tutulur.

<details><summary>Üç alıştırma ve çözüm</summary>

1. JDK 27 ile kaynak derlendi, Burp'te çalışır mı? Hedef bytecode, API sürümü ve runtime ayrı doğrulanmalıdır.
2. Saf çekirdeğe MontoyaApi vermek gerekli mi? Hayır; girdi/çıktı dönüşümüne dar arayüz yeter, testler daha bağımsız olur.
3. Yaşam döngüsünde unload sonrası ne gözlenmeli? Görünür metin boş, eylem kapalı; varsa thread/kaynak kapanmış. “Bellekte hiç kopya kalmadı” desteklenmeyen bir iddiadır.

</details>


## Kaynak ve doğrulama

30 Ekim 2026 kamu belgelerine dayalı özgün anlatım. Burp içinde import, script çalıştırma veya extension yükleme yapılmadı. Bu notun örnekleri açıklama amaçlıdır; AP07 yerel Java testlerinin sınırı ayrıca yazılıdır. Kullanıcının ürün sürümü, lisansı ve öğrenme durumu bilinmiyor.

- [Writing your first Burp Suite extension](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/first-extension)
- [Setting up your extension development environment manually](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/set-up/manual-setup)
- [Loading your extension in Burp](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/loading-in-burp)
- [burp-extensions-montoya-api](https://github.com/PortSwigger/burp-extensions-montoya-api)
- [2026.7](https://central.sonatype.com/artifact/net.portswigger.burp.extensions/montoya-api/2026.7)
- [ExtensionUnloadingHandler.html](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/extension/ExtensionUnloadingHandler.html)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/first-extension)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/set-up/manual-setup)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/loading-in-burp)
- [github.com](https://github.com/PortSwigger/burp-extensions-montoya-api)
- [central.sonatype.com](https://central.sonatype.com/artifact/net.portswigger.burp.extensions/montoya-api/2026.7)
- [portswigger.github.io](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/extension/ExtensionUnloadingHandler.html)
