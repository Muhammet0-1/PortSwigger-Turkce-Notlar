---
id: ps-b53
title: DAST API kimliğinde GraphQL yetkisi ve anahtar yaşam döngüsü
tur: ders
seviye: orta
on_kosullar:
- B49
- PF09
- B12
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/api-documentation
- https://portswigger.net/burp/documentation/dast/user-guide/api-documentation/create-api-user
- https://portswigger.net/burp/documentation/dast/user-guide/api-documentation/graphql-api/getting-started
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B49](ps-b49.md), [PF09](../temeller/ps-pf09.md), [B12](ps-b12.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST API kimliğinde GraphQL yetkisi ve anahtar yaşam döngüsü

## Hedef ve ön koşul

[B49 - DAST kullanıcı grup rol ve site izinlerini birlikte modellemek](ps-b49.md) ve [PF09 - API ve GraphQL Sözleşmesini Veri Akışıyla Okumak](../temeller/ps-pf09.md) sonrasında DAST API entegrasyonunun kimliğini, protokolünü ve işlem yetkisini ayrı tasarla. Konu DAST'ı yöneten API'dir; taranacak hedefin API güvenliği başka alandır. Hiçbir API çağrısı yapılmadı, key oluşturulmadı ve üçüncü taraf araca bağlanılmadı.

## API kullanıcıları da rol sınırındadır

DAST GraphQL ve REST API sunar; GraphQL yeni entegrasyonlar için daha geniş işlev yüzeyi olarak belgelenir. Her iki API kullanıcı izinlerini uygular. [API overview](https://portswigger.net/burp/documentation/dast/user-guide/api-documentation). API anahtarının geçerli olması her mutation'ın izinli olduğu anlamına gelmez. UI'daki başka bir kullanıcının gördüğü siteler entegrasyon kimliğine otomatik taşınmaz.

Özgün tasarımda “Rapor okuyucu” yalnız Eğitim-A'nın sonuçlarını alacak olsun. Ayrı bir “Scan başlatıcı” kimliğiyle aynı key'i kullanmak iki sorumluluğu birleştirir. Yetki matrisinde kimlik, eylem, site ve beklenen ret açık yazılır. Bir endpoint'in HTTP 200 vermesi, beklenen veri kümesinin ve izin sınırının doğru olduğunu tek başına göstermez; GraphQL sonuç ve hata alanları ayrıca yorumlanır.

## Key yeniden görülebilir bir parola ekranı değildir

API kullanıcıları web UI'ya giriş yapamaz. Key oluşturulurken saklanır; mevcut kullanıcının key'i sonradan geri alınamaz, kaybolursa yenisi üretilip kullanan yerler güncellenir. [API user](https://portswigger.net/burp/documentation/dast/user-guide/api-documentation/create-api-user). Böyle bir kimliği tarayıcı login alanında denemek yanlış arayüzdür; bu durum tek başına hesabın bozuk olduğunu göstermez.

Özgün bağımlılık çizelgesinde aynı kimliği kullanan iki CI job ve bir rapor aracı var. Key rotasyonu yalnız bir job'da yapılırsa diğerleri eski değerle hata verir. Anahtarı not dosyasına yapıştırmadan, tüketici adı ve secret referansı kaydedilir. Kontrol planı olumlu kullanım, eski referansın kaldırılması ve beklenmeyen ayrıcalıkların bulunmamasını ayrı izler. Burada rotasyon gerçekleştirilmedi.

## GraphQL çağrısının adresi ve header biçimi nettir

İşlemler `POST /graphql/v1` üzerinden gönderilir; `Authorization` değeri belgedeki API key'in kendisidir. Belge bir `Bearer` öneki istemez. [GraphQL başlangıcı](https://portswigger.net/burp/documentation/dast/user-guide/api-documentation/graphql-api/getting-started#structuring-the-graphql-call). Başka ürünün auth şemasını ezbere taşımak, doğru key ile bile hatalı istek kurabilir.

Bu not çalıştırılabilir curl vermiyor. Ağsız sözleşme kartı “yöntem POST; yol /graphql/v1; JSON GraphQL gövdesi; secret kaynağı ortamın güvenli deposu” şeklindedir. Kart gerçek server URL'si veya key içermez. HTTP yöntemi tek başına işlemin salt okunur olduğunu göstermez; GraphQL query/mutation içeriği ve resolver davranışı da önemlidir.

## En dar okuma bile kapsamı açıklamalıdır

İlk entegrasyon taslağı yalnız yetkili site adları gibi düşük hacimli bir okuma sorusu seçebilir. Fakat bu eğitimde o okuma bile gerçek sistemde yapılmadı. Beklenen yanıt şekli ve A/B site görünürlük kontrolü sentetik tablo olarak hazırlanır. Ağ hatası, auth hatası, izin hatası ve şema hatası farklı teşhislerdir; tek “API çalışmıyor” etiketi sorunu gizler.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Key UI login'de çalışmadı. API kullanıcı bozuk mu? API kullanıcılarının UI login'i yok; yanlış kanal olabilir.
2. Başka API'den alınan Bearer örneği kopyalanmalı mı? Hayır; DAST belgesi Authorization değerinde key'in kendisini kullanır.
3. Üç tüketicili rotasyon çizelgesine secret referansı ve son başarılı kontrol alanı ekle. Key değerini kaydetmeden bağımlılıkları izlemek eksik güncellemeyi görünür kılar.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [API overview](https://portswigger.net/burp/documentation/dast/user-guide/api-documentation)
- [Creating API users](https://portswigger.net/burp/documentation/dast/user-guide/api-documentation/create-api-user)
- [Getting started with the GraphQL API](https://portswigger.net/burp/documentation/dast/user-guide/api-documentation/graphql-api/getting-started)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/api-documentation)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/api-documentation/create-api-user)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/api-documentation/graphql-api/getting-started)
