---
id: ps-b85
title: API finder keşif inceleme ve güncelleme durumlarını izlemek
tur: ders
seviye: orta
on_kosullar:
- B84
- B83
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/creating-sites
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/updating-sites
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/bulk-uploading-apis
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud/Self-hosted; update mode koşulları ayrı, runtime doğrulanmadı
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B84](ps-b84.md), [B83](ps-b83.md)

**Seviye:** orta  
**Edition:** DAST Cloud/Self-hosted; update mode koşulları ayrı, runtime doğrulanmadı  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# API finder keşif inceleme ve güncelleme durumlarını izlemek

## Hedef ve ön koşul

[B84 - DAST toplu API eklemede ortak ayarın çoğalan etkisi](ps-b84.md) ve [B83 - DAST yinelenen taramada takvim yapılandırma ve sonuç sürekliliği](ps-b83.md) sonrasında API keşif kaydı, oluşturulmuş site ve gerçekten çalışmış scan arasındaki farkı durum modeliyle anlat. Cloud/Self-hosted API finder belgeleri kullanıldı; hiçbir entegrasyon bağlanmadı. Bir sağlayıcının kataloğunu okumak da ağ etkinliğidir; “scan yapılmıyor” cümlesi hiç ağ çağrısı yapılmadığı anlamına gelmez.

## New Onboarded ve Ignored farklı kararlardır

Entegrasyonun keşfettiği API New listesine gelir; inceleyip site oluşturulunca Onboarded'a geçer. İstenmeyen API Ignored'a alınabilir ve sonra New'e döndürülebilir. Liste kaynak entegrasyonu, keşif tarihi ve endpoint bilgisini sunar. [API finder durumları](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/creating-sites).

Özgün kütüphane modelimizde A keşfedilmiş, B siteye dönüştürülmüş, C geçici olarak yok sayılmış olsun. Üçü için “izleniyor” demek belirsizdir. A'nın endpoint'leri henüz incelenmemiş olabilir; B için tarama henüz başlamamış olabilir; C'nin listeden çıkarılması API'nin sağlayıcıdan silinmesi anlamına gelmez. Durum adı eylemin sınırını anlatmalıdır.

Onboarded satırı test başarısı değildir. Sentetik bir rapor site oluşturma tarihini yanlışlıkla son güvenlik kontrolü tarihi sayarsa görünürde güncel ama hiç çalışmamış kayıt üretir. Kaynak keşfi, insan kapsam kararı, site oluşturma ve koşu sonucu dört ayrı kanıt noktasıdır. Birinden diğerine otomatik başarı yükseltmesi yapılmaz.

## Kaynak kökeni aynı adlı APIleri ayırır

Yerleşik AWS/Azure/Apigee bağlantıları veya özel GraphQL push akışı API finder'a kayıt sağlayabilir. [Keşif yolları](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations). Aynı görünen ad tek başına aynı API kimliğini göstermez.

Özgün örnekte iki ayrı eğitim ortamında “katalog” adlı servis bulunsun. Ortam, kaynak entegrasyonu ve endpoint host'u kaydedilmezse incelemeci yanlış siteyi güncelleyebilir. Endpoint sayısının eşitliği de kimlik kanıtı değildir. Kaynak defteri uygulama etiketini sağlayıcı/kapsam kimliğiyle ilişkilendirir; müşteri veya hesap sırrını notlara taşımaz.

## Güncelleme politikası yeni kapsamın nasıl taşındığını değiştirir

Bulk/API finder akışında değişiklikleri önce inceleme veya API'leri otomatik güncel tutma seçilir. Yöntem seçimi gelecek otomatik endpoint güncellemelerine de uygulanır. [Update behavior](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/bulk-uploading-apis#update-behavior).

Özgün modelde bugün yalnız okuma işlevi bulunan API yarın yeni bir düzeltme işlemi eklesin. Otomatik tanım güncellemesi, ilk kapsam kararının değişmez kaldığı varsayımını zayıflatır. Özellikle uzun ömürlü schedule ile birlikte düşünülür: site adı ve takvim aynıyken içerik değişebilir. Hangi update mode ve yöntem grubunun seçildiği sonuç raporunun parçasıdır.

Güncel tutma, hedef sahibinin gelecekte ekleyeceği bütün işlemler için peşin test izni değildir. Kapsam sözleşmesi değişikliği önceden kapsıyor mu sorusu ürün ayarından ayrı yanıtlanır. Burada gerçek otomatik sync veya scan başlatılmadı.

## İki belgeyi tek koşulsuz kurala dönüştürme

Updating your API sites sayfası yeni endpoint'leri varsayılan dışarıda tutup banner üzerinden elle seçme akışını anlatır. Bulk sayfasıysa otomatik update ve gelecekteki yöntem seçimini açıkça sunar. [Elle dahil etme](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/updating-sites). İlk sayfa update mode koşulunu ayrıntılandırmadığından “her modda bütün yeniler daima dışarıda kalır” sonucu kurulmaz.

Bu, kurulu üründe hata bulduğumuz anlamına gelmez; kaynakların anlattığı koşulların tam eşleşmediği bir belge sınırıdır. Öğrenme notunda iki yol ayrı tutulur. Gerçek ürün için sürüm, oluşturma yolu, update mode ve yöntem seçimiyle birlikte davranışın doğrulanması gerekir. Burada seçilmemiş modu veya ürün sürümünü tahmin etmiyoruz.

Bu ayrım kontrol tasarımını da iyileştirir: yeni endpoint'in katalogda görünmesi, tanıma uygulanması, site scope'una alınması ve sonraki scan'de işlenmesi ayrı olaylar olarak kaydedilir. Bir notification dot yalnız inceleme gerektiren değişimi haber verebilir; bütün testlerin gerçekleştiğine dair onay değildir.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. API Onboarded listesinde. Son scan başarılı mı? Durum bunu göstermez; yalnız siteye dönüştürülmüş API kaydını anlatır.
2. Ignored API geri alındı. Sağlayıcıda API yeniden mi yaratıldı? Hayır; bu inceleme durumunun New'e dönmesidir, sağlayıcı nesnesi işlemi değildir.
3. Yeni endpoint'ler her modda kesin dışarıda mı? İki kaynak aynı koşulları açıklamıyor. Update mode/yöntem/sürüm kaydını ayır; elle dahil etme örneğini otomatik moda evrensel kural olarak taşıma.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Discovering APIs from integrations](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations)
- [Creating sites for added APIs](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/creating-sites)
- [Updating your API sites](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/updating-sites)
- [Bulk uploading APIs](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/bulk-uploading-apis)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/creating-sites)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/api-integrations/updating-sites)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/bulk-uploading-apis)
