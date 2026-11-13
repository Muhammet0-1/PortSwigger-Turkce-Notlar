---
id: ps-b87
title: Özel API finder entegrasyonunda kalıcı kimlik ve güncelleme niyeti
tur: ders
seviye: orta
on_kosullar:
- B53
- B85
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/coding-custom-integrations
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud/Self-hosted; yönetim GraphQL API için belge temelli tasarım, API
  çağrısı yok
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B53](ps-b53.md), [B85](ps-b85.md)

**Seviye:** orta  
**Edition:** DAST Cloud/Self-hosted; yönetim GraphQL API için belge temelli tasarım, API çağrısı yok  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Özel API finder entegrasyonunda kalıcı kimlik ve güncelleme niyeti

## Hedef ve ön koşul

[B53 - DAST API kimliğinde GraphQL yetkisi ve anahtar yaşam döngüsü](ps-b53.md) ve [B85 - API finder keşif inceleme ve güncelleme durumlarını izlemek](ps-b85.md) sonrasında özel kaynak kataloğunu DAST API finder'a taşırken kimlik eşlemesini ve güncelleme niyetini tasarla. Bu ders gerçek GraphQL mutation'ı veya çalışan push script'i sunmaz; resmî ön koşul ve stable identity mekanizmasını özgün kayıt örneğiyle öğretir. Ağ, hesap, token ve provider işlemi yoktur.

## Push keşif kaydı oluşturur scan sonucu değil

Yerleşik bağlantısı olmayan kaynaklar için GraphQL API üzerinden OpenAPI, SOAP WSDL veya Postman tanımları finder'a gönderilebilir. Belgede API user'ın API Uploaders grubuna eklenmesi ve gönderilen API'lerin finder'da incelenip siteye dönüştürülmesi ayrıdır. [Özel entegrasyon](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/coding-custom-integrations).

Özgün kaynaklarımız kod deposundaki bir tanım ile kurum içi katalogdaki bir servis kaydı olsun. İkisinin aynı uygulamaya ait olması olasıdır; bunu display name eşitliğinden varsaymayız. Push akışı hangi kaynak kaydının hangi API kimliğine karşılık geldiğini açık tutmalıdır. “GraphQL isteği başarılı” yalnız aktarım katmanını anlatır; kapsam seçimi ve gerçek güvenlik sonucu sonraki aşamalardır.

Bu API, taranacak uygulamanın GraphQL endpoint'i değildir; DAST yönetim düzlemidir. B53'teki kimlik/yetki ayrımı burada da geçerlidir. A29'un süreç içi dil deneyleri bir yönetim tokenı veya bu API'nin şemasını sağlamaz. Bir GraphQL motorunu bilmek, belirli ürün mutation sözleşmesinin doğrulandığı anlamına gelmez.

## Aynı unique_id güncelleme ilişkisinin anahtarıdır

Kaynak, tanım değiştiğinde script'in aynı `unique_id` ile yeniden çalıştırılmasını söyler; bu yeni kayıt oluşturmak yerine mevcut API'yi güncelleme niyetini belirtir. [Kimlik sözleşmesi](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/coding-custom-integrations#creating-a-custom-integration). Sayfa kimliğin her sistemde küresel kapsamını, yarış çözümünü veya işlem atomikliğini tarif etmiyor; bunları varsaymıyoruz.

Özgün eşleme tablosu:

| Kaynak nesne | İnsan adı | Yerel eşleme kimliği | Tanım sürümü |
|---|---|---|---|
| Eğitim katalog servisi | Katalog | egitim-katalog | D1 |
| Aynı servis yeniden adlandı | Ders katalogu | egitim-katalog | D2 |
| Ayrı test ortamı | Katalog | test-katalog | T1 |

Bu etiketler ürünün tavsiye ettiği evrensel ID biçimi değildir; kâğıt modelidir. İsim değişince key'i değiştirmek eski ve yeni sürümleri iki ayrı API gibi gösterebilir. Ayrı ortama aynı key'i vermekse yanlış kaydı güncelleme niyeti taşıyabilir. Kimlik, kullanıcıya görünen ada göre her çalıştırmada yeniden uydurulmamalıdır.

## Aynı kimlik bütün retry garantilerini vermez

Sentetik bir aktarımda yanıt alınmadan bağlantı kaybı olduğunu düşün. Kaydın uzak tarafta oluşup oluşmadığı bilinmiyor olabilir. Aynı stable ID yeniden gönderim niyetini daha açık kılar; fakat burada belgelenmeyen tam idempotency, transaction veya exactly-once garantisi icat edemeyiz.

İyi tasarım kanıtı kaynak sürümü, gönderim niyeti, görülen sonuç ve son gözlenen katalog durumunu ayrı tutar. Hata mesajı ile eksik yanıt aynı değildir. Bir script'in sıfır exit code dönmesi bütün öğelerin doğru kimlikle güncellendiğini tek başına göstermez; öğe bazındaki sonuç ilişkisi gerekir. Bu ders böyle bir client yazıp çalıştırmadı.

## Kaybolan kaynak satırını silme izni sayma

Özgün katalog okuması bir defa boş dönsün. Kaynak geçici erişim hatası mı verdi, filtre mi değişti, servis gerçekten mi kaldırıldı? Bu nedenler ayrılmadan DAST kayıtlarını yok etme planı yapılmamalıdır. Okunan kısa sayfa otomatik silme veya provider kaybolma reconciliation sözleşmesi sunmaz.

Bu belirsizlik bağımsız öğretim katkısıdır: güncelleme akışını bilmek bütün yaşam döngüsünü bilmek değildir. Ekleme/güncelleme, kaynak sahipliği, devreden çıkarma ve site üzerindeki test geçmişi ayrı politikalar gerektirir. Var olan örnek depoya bağlantı verilmesi de o depodaki kodun bu çalışmada incelendiği veya güvenilir biçimde çalıştırıldığı anlamına gelmez.

## Kaynak sürümü ile çalışma yetkisini birlikte kaydet

Tanım içerik değişikliği izin kapsamını etkileyebilir. Eşleme doğru API'yi güncellese bile yeni endpoint'ler için B85'teki review/auto update kararı geçerlidir. Stable ID, scope onayı değildir. Katalog satırına tam credential veya gerçek kişisel veri eklemek de kimlik takibi için gerekli değildir; kaynak referansı ve içerik sürümü yeterli bir başlangıçtır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Display name değişince unique_id de değişti. Olası sonuç ne? Aynı API'nin güncellemesi yerine yeni kayıt niyeti oluşur; kaynak nesne kimliği ad değişiminden ayrılmalıdır.
2. Test ve eğitim ortamına aynı key verildi. Sadece isimler aynı diye doğru mu? Hayır; ayrı nesneler yanlış eşlenebilir. Ortam/source kimliği açık tutulur; gerçek ID kapsamı API sözleşmesiyle doğrulanır.
3. Kaynak bir koşuda boş döndü. Tüm eski kayıtlar silinmeli mi? Bu sonuç çıkmaz; kaynak hatası ile gerçek devreden çıkarma ayrılmalı. Okunan belge otomatik silme yetkisi veya davranışı tanımlamaz.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Coding custom integrations with GraphQL API](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/coding-custom-integrations)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/coding-custom-integrations)
