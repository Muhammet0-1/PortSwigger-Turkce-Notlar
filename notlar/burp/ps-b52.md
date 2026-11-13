---
id: ps-b52
title: DAST CI entegrasyonlarında çalışan konumu ve site kimliği
tur: ders
seviye: orta
on_kosullar:
- B48
- B50
- B49
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/ci-cd/ci-driven-scans
- https://portswigger.net/burp/documentation/dast/user-guide/ci-cd/ci-driven-scans/getting-started
- https://portswigger.net/burp/documentation/dast/user-guide/ci-cd/plugins/integration-types
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B48](ps-b48.md), [B50](ps-b50.md), [B49](ps-b49.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST CI entegrasyonlarında çalışan konumu ve site kimliği

## Hedef ve ön koşul

[B48 - DAST dağıtımında yönetim sunucusu ile tarama konumunu ayırmak](ps-b48.md) ve [B50 - DAST site ağacında ayar mirası ve etkin yapılandırma](ps-b50.md) sonrasında container tabanlı CI-driven scan, plugin site-driven scan ve legacy Burp scan seçeneklerini birbirine karıştırma. Bu bir pipeline kurulum dosyası değildir; Docker indirilmedi, runner başlatılmadı, secret eklenmedi veya hedefe bağlantı kurulmadı.

## CI-driven scan worker yaşam döngüsünü taşır

CI-driven modelde Scanner Docker container içinde çalışır; dashboard içeren dağıtımda sonuçları DAST'a iletebilir. YAML scope, başlangıç, login ve scan davranışını tanımlar. [CI-driven model](https://portswigger.net/burp/documentation/dast/user-guide/ci-cd/ci-driven-scans). B48'deki dashboard'suz yol benzer container fikrini kullansa da sonuç yönetim sınırı farklıdır.

Özgün pipeline taslağında Build-A geçici uygulamayı kuruyor, Build-B başka bir dalın sürümünü kuruyor olsun. Hedef URL'yi sabit bir kalıcı ortama bağlamak, testin yeni build'e yapıldığı iddiasını bozabilir. Build kimliği, hedef dağıtım kimliği ve scan sonucu tek kayıt zincirinde tutulur. Container'ın başarılı çıkışı tek başına bu ilişkiyi doğrulamaz.

## Correlation id uygulama kimliğini düzenler

Başlangıç belgesi dashboard görünürlüğü için isteğe bağlı correlation ID'yi açıklar; sonuçlar bu adla siteye bağlanır, alan en çok 64 karakterdir. API user ve self-hosted TLS zinciri gereksinimleri de ayrıdır. [Başlangıç koşulları](https://portswigger.net/burp/documentation/dast/user-guide/ci-cd/ci-driven-scans/getting-started). Burada gerçek anahtar veya endpoint komutu verilmedi.

Özgün karşıörnekte bütün ekipler `egitim` correlation değerini kullanıyorsa farklı uygulama/ortam sonuçlarının anlamı karışabilir. Her build'de rastgele yeni kimlik üretmek de uzun dönem karşılaştırmasını parçalayabilir. Tasarım kararı uygulama, ortam ve profil ilişkisini açıklar; sırrı veya kişisel veriyi kimliğe koymaz. Bu ad seçimi hedef scope'unu otomatik sınırlamaz.

## Site-driven plugin başka bir modeldir

Plugin entegrasyonunda site-driven yaklaşım DAST'taki site kaydı ve ayarlarını kullanır; CI'dan scope veya default scan config override edilmez. Legacy Burp scan ise site eşleştirmesi ve daha çok elle ayar taşır; scope/config değişimleri trend karşılaştırmasını etkileyebilir. [Entegrasyon türleri](https://portswigger.net/burp/documentation/dast/user-guide/ci-cd/plugins/integration-types). “CI kullanılıyor” bilgisi hangi modelin seçildiğini anlatmaya yetmez.

Özgün tasarımda aynı uygulamanın kısa ve kapsamlı profilleri ayrı site kayıtlarıyla tutulursa hangi trendin hangi kapsama ait olduğu görülebilir. Bir koşuda kapsamlı, diğerinde dar ayarla aynı sayısal çizgiyi sürdürmek bulguların gerçekten düzeldiği izlenimini yaratabilir. Bu ders belirli plugin'i kurmadığı için ayar davranışını runtime doğrulanmış saymıyor.

## Artifact ve politika farklı sonuç katmanlarıdır

JUnit dosyası scanner bulgularını CI biçiminde taşır; request/response kanıtı hassas içerik barındırabilir. [Sonuçlar](https://portswigger.net/burp/documentation/dast/user-guide/ci-cd/ci-driven-scans/getting-started#scan-results). Pipeline'ın geçme/kalma kararıyla testin tamamlanması ve kapsamın yeterliliği ayrı kaydedilir. Auth hatasıyla eksik kalan scan'in yeşil bir build'e dönüşmesi, uygulama güvenliğinin kanıtı olamaz.

İnceleme defterinde üç durum tutulur: worker tamamlandı mı, beklenen kapsam incelendi mi, politika eşiği karşılandı mı? Artifact eksikse “sıfır bulgu” varsayılmaz. Sonuç, uygulama sürümü ve etkin profil olmadan tek başına uzun dönem güvenlik yorumu taşımaz.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. CI container koştu, yeni commit test edildi mi? Hedef dağıtım kimliğiyle ilişki gösterilmeden söylenemez.
2. Site-driven plugin'de CI tarafı scope'u serbestçe ezer mi? Belge site ayarlarının DAST'tan yönetildiğini belirtir; legacy modelle karıştırılmaz.
3. Build, ortam, correlation, profil, kapsam ve artifact alanlarından sonuç kaydı tasarla. Aynı grafik altında karşılaştırılan koşullar görünür olmalıdır.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Integrating CI-driven scans](https://portswigger.net/burp/documentation/dast/user-guide/ci-cd/ci-driven-scans)
- [Getting started with CI-driven scans](https://portswigger.net/burp/documentation/dast/user-guide/ci-cd/ci-driven-scans/getting-started)
- [Integration types for CI/CD platforms](https://portswigger.net/burp/documentation/dast/user-guide/ci-cd/plugins/integration-types)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/ci-cd/ci-driven-scans)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/ci-cd/ci-driven-scans/getting-started)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/ci-cd/plugins/integration-types)
