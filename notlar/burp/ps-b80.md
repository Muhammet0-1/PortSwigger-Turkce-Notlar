---
id: ps-b80
title: DAST API tanımında dosya URL ve sürüm kapsamını izlemek
tur: ders
seviye: orta
on_kosullar:
- PF09
- B50
- B78
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/adding-single-api
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/configure-endpoints
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve Self-hosted; format desteği 2026-10-30 belge gözlemi
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF09](../temeller/ps-pf09.md), [B50](ps-b50.md), [B78](ps-b78.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve Self-hosted; format desteği 2026-10-30 belge gözlemi  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST API tanımında dosya URL ve sürüm kapsamını izlemek

## Hedef ve ön koşul

[PF09 - API ve GraphQL Sözleşmesini Veri Akışıyla Okumak](../temeller/ps-pf09.md), [B50 - DAST site ağacında ayar mirası ve etkin yapılandırma](ps-b50.md) ve [B78 - DAST başlangıç URLsi ile etkin tarama kapsamını ayırmak](ps-b78.md) sonrasında API tanımının nereden geldiğini, hangi sürümün kullanıldığını ve endpoint seçiminin neyi kapsadığını açıkla. Ders DAST Cloud/Self-hosted dokümanlarına dayanır. API tanımı yüklenmedi, URL doğrulama çağrısı yapılmadı, hedef taranmadı. B53'teki DAST yönetim API'si ile burada taranacak uygulama API'sini birbirine karıştırma.

## Tanım formatı ile uygulamanın kendisi farklıdır

Kaynak Postman, OpenAPI, SOAP WSDL, GraphQL URL, Burp XML ve HAR girişlerini listeler. GraphQL için introspection gerekir; OpenAPI 3.1 tam, 3.2 geçici destek olarak belirtilir. Postman environment dosyası değişkenleri collection ile birleştirebilir. [Destek gözlemi](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis#adding-api-definitions). Bu liste 30 Ekim belge görünümüdür; kurulu sürümde denenmedi.

Özgün kütüphane API'miz üç işlem sunuyor olsun: kart listele, tek kart oku, kart düzenle. Tanım dosyası yalnız ilk ikisini içeriyorsa bütün dosya başarıyla ayrıştırılsa da üçüncü işlem için kapsam kanıtı yoktur. Tersine, eski bir tanım artık kaldırılmış işlemi içeriyorsa o satırın listede bulunması işlevin canlı olduğunu göstermez. API sözleşmesi, uygulanan deployment ve gözlenen trafik üç ayrı bilgi kaynağıdır.

Environment değerleri de yalnız yazım kolaylığı değildir. Sentetik collection'daki `ortam_hostu` eğitim sunucusu yerine farklı bir hosta çözülürse aynı request adı başka hedefe işaret edebilir. Birleştirmeden sonra ortaya çıkan gerçek host/path örnekleri izin sınırıyla karşılaştırılmalıdır. Bu modelde gerçek environment veya credential okunmadı.

## Dosya yüklemek ve URL göstermek farklı zaman sözleşmeleridir

Yüklenen tanım yenisi yüklenene kadar kullanılır; URL ile tanımlanan kaynak her scan için güncel sürümden alınır. GraphQL dosya yüklemesi desteklenmez. URL için Validate erişim ve ayrıştırmayı kontrol edip endpoint listesini oluşturabilir. [Tek API ekleme](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/adding-single-api).

Özgün zaman çizgimizde pazartesi tanım D1, perşembe D2 olsun. Dosyayla oluşturulan siteye yeniden yükleme yapılmadıysa yeni uygulama işlevlerini otomatik öğrendiğini varsayamayız. URL kullanan sitede ise iki koşu aynı adresi yazsa da farklı tanım içeriği kullanabilir. Bu iki seçenekten birini her koşulda üstün ilan etmiyoruz: biri sabit artifact takibini, diğeri değişen kaynağın izini açık tutmayı gerektirir.

İyi karşılaştırma kaydı site adı yanında tanımın kökeni, zamanı, eldeki hash/sürüm bilgisi ve seçilen endpoint kümesini taşır. Kaynak bu alanların hepsini otomatik dışa aktaran belirli bir özellik vaat etmiyor; bu bizim kanıt modelimizdir. URL metninin aynı kalması içerik eşitliğinin yerine geçmez.

## Validate erişimi işlev yetkisiyle eşitleme

Tanım sunucusundan JSON alınması, API endpoint'lerine erişilebildiğini veya doğru kullanıcı rolünün seçildiğini göstermez. Sentetik örnekte doküman sunucusu açık, kart API'si ayrı kimlik doğrulaması istiyor olsun. Validate sonucunu “kimlikli tarama hazır” diye kaydetmek iki güven sınırını birleştirir. B82 bu kimlik katmanlarını ayrıntılandırır; burada yalnız tanım edinme adımı göz önündedir.

Postman URL'sini yeniden Validate etmek, elle düzenlenmiş site credential'larını kaynaktan çıkarılan değerlerle değiştirebilir. [Validate notu](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/adding-single-api#adding-api-definitions-by-providing-a-url). Bu nedenle masum görünen bir “tekrar doğrula” eylemi ilerideki koşulun kimlik girdisini etkileyebilir. Ders bunu kaynak davranışı olarak açıklar; gerçek secret veya site değişikliği yapmaz.

## Endpoint listesi kapsamın gözden geçirilmiş sürümüdür

Endpoints görünümü ilgili formatın yöntem/operation, host, path/query ve content type ayrıntılarını sunar. [Endpoint görünümü](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/configure-endpoints). Özgün örnekte aynı `/kart/7` yolu GET ve başka bir yöntemle farklı iş yapabilir. Yalnız path saymak işlem kümesini eksik temsil eder; SOAP'taki operation adını HTTP yöntemiyle aynı sütun gibi yorumlamak da yanıltır.

Bir endpoint'in listede seçilmiş olması, o işlemin başarıyla çalıştırıldığı kanıtı değildir. Kaynak taranabilirlik için ayrıca koşullar bulunduğunu bildirir; bu kısa dersten bütün format gereksinimlerini türetmiyoruz. Ayrıştırılmış, seçilmiş, erişilmiş ve audit edilmiş durumları ayrı kaydet. Erişim veya auth sorunu varsa “seçili 40 endpoint” sayısı 40 doğrulanmış işlev anlamına gelmez.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. URL değişmedi, sonuç farkı var. Tanım içeriği de aynı mı? Çıkarılamaz; URL kaynağı her koşuda güncel içerik sağlayabilir. İçerik/sürüm izini karşılaştır.
2. D1 dosyası yüklü, uygulama D2'ye geçti. Yeni endpoint otomatik kapsamda mı? Yeniden yükleme veya ayrı keşif kanıtı olmadan söylenemez.
3. Tanım Validate geçti, API 401 veriyor. Çelişki mi? Hayır; tanım edinme ile endpoint kimliği farklıdır. İki katmanı ayrı kontrol satırı olarak çiz.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Scanning APIs](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis)
- [Adding a single API](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/adding-single-api)
- [Viewing and configuring API endpoints](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/configure-endpoints)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/adding-single-api)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/configure-endpoints)
