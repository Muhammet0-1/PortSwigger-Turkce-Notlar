---
id: ps-b86
title: DAST sağlayıcı entegrasyonunda keşif yetkisi ve eksik katalog
tur: ders
seviye: orta
on_kosullar:
- B85
- B49
- B82
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/aws
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/azure
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/apigee
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud/Self-hosted; provider ve tanım yerleşimi koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B85](ps-b85.md), [B49](ps-b49.md), [B82](ps-b82.md)

**Seviye:** orta  
**Edition:** DAST Cloud/Self-hosted; provider ve tanım yerleşimi koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST sağlayıcı entegrasyonunda keşif yetkisi ve eksik katalog

## Hedef ve ön koşul

[B85 - API finder keşif inceleme ve güncelleme durumlarını izlemek](ps-b85.md), [B49 - DAST kullanıcı grup rol ve site izinlerini birlikte modellemek](ps-b49.md) ve [B82 - DAST API kimliğinde tanım erişimi token yenileme ve yetki kapsamı](ps-b82.md) sonrasında AWS, Azure ve Apigee entegrasyonlarında keşif yetkisini endpoint tarama kimliğinden ayır. Üç resmî sayfa Cloud/Self-hosted için incelendi. Servis hesabı oluşturulmadı, key/secret/private key okunmadı, dış sağlayıcıya giriş veya API çağrısı yapılmadı.

## Read only sağlayıcı erişimi scan izni değildir

Üç bağlantı da sağlayıcıdan salt okunur keşif erişimi ve API finder'a sonuç üretme olarak anlatılır; setup sırasında API oluşturma veya scan yoktur. DAST'ta Modify Settings yetkisi gerekir. [AWS](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/aws), [Azure](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/azure), [Apigee](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/apigee).

Özgün ekip modelinde katalog okuyucu kimliği tanımları görebilir; uygulama servis hesabı ise seçilmiş endpoint'leri kullanabilir. Bunların ayrı olması normaldir. Katalogda yüz API görmek hepsinin tarama yetkisini sağlamaz. DAST yönetim rolü, sağlayıcı read yetkisi ve hedef uygulama yetkisi üç ayrı satırda tutulur.

Bu ayrım secret yönetimini de sadeleştirir. Sağlayıcının özel anahtarını API endpoint auth alanına taşımak bir rol eşleştirmesi değildir. Gereken credential türü hangi bağlantının kimliğini doğruladığına göre seçilir; eğitim notu değerleri değil amaçları kaydeder.

## Üç sağlayıcının keşif filtresi aynı değildir

| Kaynak | Belgedeki keşif sınırı | Eksik sonucun olası anlamı |
|---|---|---|
| Amazon API Gateway | REST ve HTTP API; seçilen region | Başka region veya farklı API türü bu bağlamda görünmeyebilir |
| Azure API Management | İndirilebilir OpenAPI tanımı | Tanımsız veya SOAP-only API keşfedilmez |
| Apigee | X/hybrid; proxy revision resource olarak ekli OpenAPI | Edge veya yalnız Spec Store içeriği desteklenmez |

Bu tablo [AWS bağlantı](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/aws#connecting-to-amazon-api-gateway), [Azure kapsam](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/azure) ve [Apigee kapsam](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/apigee) açıklamalarına dayanır. Kurulu entegrasyonla ölçülmüş envanter değildir.

Özgün örnekte sağlayıcı portalında beş API, finder'da üç API görülüyor olsun. Aradaki iki fark hemen “silinmiş servis” diye yorumlanmaz. Tür, tanım yerleşimi, provider kapsamı ve güncel discovery durumu tek tek karşılaştırılır. Uygulamanın varlığı ile bu connector'ın onu keşfedebilmesi ayrı olgulardır. Hiç sonuç çıkmaması da ortamda hiç API bulunmadığı anlamına gelmez.

## Kimlik doğrulaması doğru kaynağı okuduğunu tek başına göstermez

AWS belgesi credential doğrulama için `sts:GetCallerIdentity`, keşif için `apigateway:GET` izinlerini ayırır. Azure instance kapsamındaki API Management Service Reader rolünü; Apigee ilgili projede Apigee Read-Only Admin rolünü belirtir. [AWS ön koşul](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/aws#prerequisites), [Azure](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/azure#prerequisites), [Apigee](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/apigee#prerequisites).

Sentetik örnekte credential geçerli fakat yanlış eğitim subscription/organization seçilmiş olsun. Başarılı bağlantı mesajı beklenen uygulama envanterinin doğruluğunu kanıtlamaz. Konfigürasyon kimliği ile beklenen provider nesnesi karşılaştırılır. Aynı hesapta farklı projelerin benzer isimleri olduğunda tam kaynak ilişkisi gerekir; sadece görünen etiket yeterli değildir.

## Keşif takvimi ile scan takvimi farklıdır

Bağlantı sayfaları provider güncellemelerinin düzenli kontrolünü tarif eder. Azure/Apigee için minimum 15 dakika belirtilir; bunu AWS'e belgelenmeden genellemiyoruz. [Azure bağlantı](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/azure#connecting-to-azure-api-management), [Apigee bağlantı](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/apigee#connecting-to-google-apigee).

Özgün zaman çizgisinde provider öğle saatinde değişir, finder daha sonra öğrenir, insan incelemesi akşam yapılır, scan ertesi gün çalışır. Bu dört tarih aynı değildir. Discovery schedule'ın sık olması güvenlik değerlendirmesinin aynı sıklıkta tamamlandığını göstermez. B83 scan takvimini, B85 yeni endpoint kararını ayrı tutar.

Credential süre dolumu veya izin değişimi keşfi durdurursa eski liste hâlâ eğitim kaydında bulunabilir. Son görülen içerikle son başarılı eşitleme zamanını ayırmak bu nedenle önemlidir. Belirli secret ömrünü bütün hesaplara genellemiyoruz; gerçek kayıtların geçerlilik koşulu kendi ortamında doğrulanmalıdır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Provider bağlantısı başarılı, bütün API'ler bulundu mu? Hayır; provider kapsamı ve connector'ın desteklediği tanım/tür koşulları ayrıca incelenir.
2. Apigee tanımı yalnız Spec Store'da. Finder'da görünmemesi servis yok demek mi? Hayır; kaynak belirli revision resource yerleşimini destekler.
3. Discovery 15 dakikada bir. Her API 15 dakikada taranıyor mu? Hayır; keşif, kapsam kararı ve scan ayrı zaman çizgileridir.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Integrating with AWS](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/aws)
- [Integrating with Azure API Management](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/azure)
- [Integrating with Google Apigee](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/apigee)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/aws)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/azure)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/apigee)
