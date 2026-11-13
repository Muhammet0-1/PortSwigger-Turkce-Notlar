---
id: ps-b84
title: DAST toplu API eklemede ortak ayarın çoğalan etkisi
tur: ders
seviye: orta
on_kosullar:
- B80
- B82
- B50
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/bulk-uploading-apis
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud/Self-hosted; bulk scanning pool adımı Self-hosted koşullu
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B80](ps-b80.md), [B82](ps-b82.md), [B50](ps-b50.md)

**Seviye:** orta  
**Edition:** DAST Cloud/Self-hosted; bulk scanning pool adımı Self-hosted koşullu  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST toplu API eklemede ortak ayarın çoğalan etkisi

## Hedef ve ön koşul

[B80 - DAST API tanımında dosya URL ve sürüm kapsamını izlemek](ps-b80.md), [B82 - DAST API kimliğinde tanım erişimi token yenileme ve yetki kapsamı](ps-b82.md) ve [B50 - DAST site ağacında ayar mirası ve etkin yapılandırma](ps-b50.md) sonrasında çok sayıda API'yi tek işlemde eklemenin hangi ayarları birlikte yaydığını açıkla. Cloud/Self-hosted belgeleri incelendi; scanning pool seçimi kaynakta Self-hosted koşuluyla gösteriliyor. Dosya yüklenmedi, credential girilmedi veya site yaratılmadı.

## Çok dosya tek site demek değildir

Her dosya veya URL ayrı API site üretir. Sites menüsünden dosya/URL import'u ile API finder'dan seçilmiş API'ler için site oluşturma yollarının ekran adımları farklıdır. [Toplu ekleme](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/bulk-uploading-apis). Aynı sihirbazın görülmesi girdilerin aynı kökene sahip olduğunu göstermez.

Özgün örneğimiz üç tanım içerir: katalog, ödünç verme ve bildirim. Bir toplu işlemden sonra üç site beklemekle bütün endpoint'leri tek siteye birleştirmek farklı beklentilerdir. Raporların ve sonraki ayar değişimlerinin hangi siteye bağlı olduğunu bilmek için kaynak tanım→site eşlemesi korunur. Aynı ada benzeyen iki dosyanın farklı ortamları temsil etmesi mümkündür; yalnız görünen isimle birleştirilmez.

## Tek auth girdisi birçok siteye yayılabilir

Toplu eklemede elle eklenen authentication bütün sitelere uygulanır. Network adımında ortak proxy/header/cookie ayarları bulunur. Varsayılan scan yapılandırması üst klasörde tanım varsa onu miras alır; özel yapılandırma seçilebilir. [Auth](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/bulk-uploading-apis#authentication), [network ve config](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/bulk-uploading-apis#network).

Kendi modelimizde iki eğitim API'si aynı rolü, üçüncü API başka servise ait dar bir kimliği gerektirsin. İlkine uygun credential'ı bütün gruba eklemek üçüncünün niyetini doğru temsil etmez. API'lerin teknik olarak aynı formatta olması aynı auth sözleşmesini paylaşmaları anlamına gelmez. Uygun gruplama yalnız dosya uzantısına göre değil, ortak hedef/rol/ağ beklentisine göre düşünülmelidir.

Ön kontrol tablosunda her site için beklenen host, ortam, auth amacı, ağ yolu ve parent klasör yer alır. Bir satır farklıysa ortak ayarın etkisi ayrıca değerlendirilir. Aynı klasöre koymak da görünüm tercihiyle sınırlı değildir; B50'nin miras modeli etkin scan koşulunu değiştirebilir. Bu tablo bir ürün config dosyası değildir; sentetik inceleme aracıdır.

## Import yolu hangi seçimleri gösterdiğini etkiler

API finder akışında update davranışı ve yöntem seçimi vardır; Sites yolunda import türü ve review upload adımları vardır. Yöntem seçimindeki Other, PATCH/HEAD/OPTIONS ve standart dışı yöntemleri kapsar; seçim gelecekteki otomatik endpoint güncellemelerini de etkiler. [Yöntemler](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/bulk-uploading-apis#select-methods).

Özgün katalogda GET okumalarıyla PATCH düzeltmeleri farklı izin gerektirsin. Other kutusunu “önemsiz yöntemler” diye etiketlemek hatalıdır; iş anlamı checkbox adından türetilemez. POST da her uygulamada aynı etkiyi taşımaz. Yöntem seçimi, hedef sahibinin tanımladığı işlem izinlerini tek başına uygulayan tam bir iş kuralı motoru değildir.

Bir eğitim kaydı ekran görüntüsünü başka giriş yolunun bütün adımlarına şablon yapmamalıdır. “Bu ekranda yöntem seçmedim, o halde bütün gelecek yöntemler dışarıda” gibi sonuçlar ürünün hangi akışında bulunulduğu açıklanmadan kurulamaz. B85 güncelleme politikasını ayrı ele alır.

## Parse başarısı ile doğru kapsam farklı kontrollerdir

Review upload, oluşturulacak siteleri gözden geçirmeye ve parse hatası logunu indirmeye izin verir. Import sonrasında auth/config site bazında düzenlenebilir ve scan planlanabilir. [Review](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/bulk-uploading-apis#review-upload), [sonraki işler](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/bulk-uploading-apis#after-bulk-upload).

Özgün örnekte üç dosyanın ikisi ayrıştırılsın, üçüncü hata versin. Başarılı ikinin varlığı üçüncü API'nin güvenlik incelemesini tamamlamaz. Başarısız satırın sessizce kapsam raporundan düşmesi toplam tamamlanma oranını yanıltır. Defter, istenen kaynaklar, oluşturulan siteler ve eksik kalanları birlikte tutar.

Bir dosya başarıyla ayrışıp yanlış ortama çözülmüş olabilir. Bu nedenle parse başarısı yalnız biçim katmanıdır; izin sınırı ve uygulama kimliği ayrıca kontrol edilir. Kaynak da içe aktarılan sitelerin bütün URL kapsamı için izin gereğini vurgular. Bu ders belge okumasının ötesinde hiçbir import yapmadı.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Üç dosya tek toplu işlemde yüklendi. Tek birleşik site mi beklenir? Hayır; belge her tanım için ayrı site oluşturur. Kaynak→site eşlemesi kaydedilir.
2. Elle eklenen auth yalnız ilk siteye mi uygulanır? Hayır, toplu gruba yayılır. Farklı auth amaçlarını aynı ortak ayarla yanlış temsil etme.
3. İki dosya geçti, biri parse hatası verdi. Raporu nasıl yazarsın? İstenen üç, oluşturulan iki, ayrıştırılamayan bir kaynak ayrı gösterilir; eksik API tamamlanmış sayılmaz.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Adding APIs to DAST](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis)
- [Bulk uploading APIs](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/bulk-uploading-apis)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/bulk-uploading-apis)
