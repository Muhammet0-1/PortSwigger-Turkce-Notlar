---
id: ps-b56
title: DAST rapor dışa aktarımında seçim kimliği ve kanıt kaybı
tur: ders
seviye: orta
on_kosullar:
- B54
- B55
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/generate-reports
- https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/managing-issues
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B54](ps-b54.md), [B55](ps-b55.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST rapor dışa aktarımında seçim kimliği ve kanıt kaybı

## Hedef ve ön koşul

[B54 - DAST issue durumunda insan kararı kural kapsamı ve geri alma](ps-b54.md) ve [B55 - DAST yeniden test ve trendlerde kaybolan bulgunun anlamı](ps-b55.md) sonrasında CSV, PDF/HTML ve XML çıktılarının farklı kapsam ve kimlik bilgilerini taşıdığını açıkla. Cloud/self-hosted rapor belgeleri kullanıldı. Gerçek rapor indirilmedi, email ayarlanmadı veya üçüncü kişiye dosya gönderilmedi.

## Bir rapor bütün issue kümesi değildir

Standard raporda severity ve false-positive dahil etme seçimi vardır. Issue listesi CSV'si aktif filtrelere uyar ve en fazla 100.000 issue içerir. [Rapor üretimi](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/generate-reports#download-a-standard-report), [CSV](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/managing-issues#downloading-issues-as-a-csv-file). Dosyada bir kaydın bulunmaması, kaydın sistemde olmadığı veya düzeltildiği anlamına gelmez.

Özgün senaryoda yalnız High/Medium raporu paylaşılmış, Low ve false positive dışarıda bırakılmış olsun. Alıcı “yalnız iki issue var” diyebilir; doğru ifade “seçilen filtrede iki issue var” olmalıdır. Export sözleşmesi scan kimliği, seçim ayarları, tarih ve amaç alanlarını taşır. Böylece farklı filtreli iki dosya yanlış biçimde eşit kapsam kabul edilmez.

## Compliance çıktısı sertifika değildir

Kaynak güncel compliance rapor türlerini listeler ve raporun tek başına standarda uyum veya uyumsuzluk garantisi olmadığını belirtir. [Compliance raporu](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/generate-reports#download-a-compliance-report). Ders standardın hukuki/denetim yorumunu yapmaz; scanner çıktısının sınırını öğretir.

Özgün kurum modelinde süreç kontrolü, fiziksel erişim ve uygulama taraması farklı kanıt kaynaklarıdır. Tarama raporunun bir başlıkla etiketlenmesi diğer kanıtları oluşturmaz. Bu yüzden teslim cümlesi “seçili scan bulgularının ilgili rapor biçimi” şeklinde dar tutulur. Ürün veya sürüm değişince rapor şablonu da değişebileceğinden tarihi kaydetmek gerekir.

## XML alanları farklı kimlik sorularını yanıtlar

XML'de serialNumber issue örneğini, type issue türünü tanımlar; type farklı Burp instance'larında sabittir. Path query içermez; location giriş noktası gibi ek bağlam taşıyabilir. Request/response Base64 niteliğiyle kodlanabilir. [XML alanları](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/generate-reports#export-issue-data). Bir type değerini bütün tekil issue'ların kimliği gibi kullanmak veri kaybına yol açar.

Özgün içe alma tasarımında iki farklı path aynı type'a sahip olsun. Sözlük anahtarı yalnız type seçilirse ikinci kayıt ilkini ezer. Yalnız path seçmek de aynı yerde farklı türleri veya giriş noktalarını birleştirebilir. Kaynak sistem kimliği ve issue örneği ilişkisinin korunması gerekir; kaynakta instance içi anlam taşıyan kimliği küresel benzersiz varsaymayız.

## Encoding ve sunum veri azaltma değildir

Base64, HTTP kanıtını gizli hale getirmez. PDF'ye dönüştürmek de request/response içindeki oturum değerlerini kendiliğinden temizlemez. Özgün teslim planı alıcının ihtiyacı olan alanları seçer, gerçek secret'ların yer almadığını kontrol eder ve ham kanıtla azaltılmış raporu farklı sürümler olarak tutar. Bu derste gerçek içerik bulunmadığı için redaksiyon yapılmış iddiası yoktur.

Otomatik email summary ayrı bir dış iletişim eylemidir; self-hosted durumda SMTP ayarı gerekebilir. Kaynakta özelliğin bulunması, bu eğitim çalışmasında alıcı eklemeye yetki vermez. Burada yalnız yapılandırmanın anlamı okunmuştur; bildirim gönderilmedi.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Low kayıt PDF'de yok. Sistemden silinmiş mi? Filtre nedeniyle dışarıda kalmış olabilir.
2. XML type aynı olan iki issue tek kayıt mı? Hayır; type zafiyet sınıfını tanımlar, örnek kimliğini değil.
3. Export manifest'ine scan, filtre, tarih, kaynak instance ve artifact amacı alanları ekle. Farklı dosyalar aynı kapsamı taşımadığında karşılaştırma sınırı görünür olur.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Downloading reports](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/generate-reports)
- [Managing issues in Burp Suite DAST](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/managing-issues)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/generate-reports)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/managing-issues)
