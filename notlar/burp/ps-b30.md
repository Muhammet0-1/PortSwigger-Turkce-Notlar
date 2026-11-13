---
id: ps-b30
title: Collaborator etkileşimini güvenlik etkisinden ayırmak
tur: ders
seviye: orta
on_kosullar:
- B29
- PF04
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/collaborator
- https://portswigger.net/burp/documentation/collaborator/server
- https://portswigger.net/burp/documentation/collaborator/uses
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Professional / DAST; masaüstü UI adımları Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B29](ps-b29.md), [PF04](../temeller/ps-pf04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Professional / DAST; masaüstü UI adımları Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Collaborator etkileşimini güvenlik etkisinden ayırmak

## Hedef ve ön koşul

[B29 - Scanner bulgusunu confidence ve karşı kontrollerle değerlendirmek](ps-b29.md) ve DNS/HTTP bilgisiyle OAST olayını doğru güven sınırına yerleştir. Collaborator Scanner entegrasyonu Professional/DAST, elle Collaborator aracı Professional içindir. Bu notta gerçek payload üretilmedi, domain çözülmedi, hedefe veya Collaborator sunucusuna test isteği gönderilmedi.

## Üç ayrı ağ yolu düşün

Collaborator modelinde benzersiz işaret taşıyan girdi hedefe gönderilir; ilgili bileşen Collaborator'a etkileşim oluşturabilir; Burp sonuçları polling ile alır. DNS, HTTP/HTTPS ve SMTP/SMTPS servisleri kullanılabilir. [Genel model](https://portswigger.net/burp/documentation/collaborator) ve [sunucu](https://portswigger.net/burp/documentation/collaborator/server).

```mermaid
sequenceDiagram
 participant T as Test aracı
 participant U as Eğitim uygulaması
 participant O as OAST gözlem sunucusu
 T->>U: İşaretli girdi (tasarım)
 U->>O: Olası dış etkileşim
 T->>O: Sonuç sorgusu
 O-->>T: Kaydedilmiş etkileşim bilgisi
```

Bu üç yolun başarı koşulları ayrıdır. Test aracı polling yapabilse de uygulamanın çıkış ağı engellenebilir. Hedefin DNS sorgusu gözlenmesi HTTP bağlantısının tamamlandığını söylemez. “Yanıt göremiyorum” problemini OAST çözebilir; fakat OAST bütün belirsizlikleri otomatik çözmez.

## Sentetik olay defteri

Özgün kurguda uygulama bir profil resminin URL'sini alıyor. Kullanıcı kontrollü dış resim yüklemek tasarımın beklenen işlevi olabilir. Aynı dış etkileşim, başka bağlamda beklenmeyen sunucu erişimine işaret edebilir. [Typical uses](https://portswigger.net/burp/documentation/collaborator/uses#external-service-interaction) dış servis etkileşiminin her zaman zafiyet olmadığını açıkça belirtir.

| Temsilî kayıt | Desteklediği dar gözlem | Tek başına desteklemediği iddia |
|---|---|---|
| X için DNS sorgusu | X adı çözülmeye çalışıldı | HTTP tamamlandı |
| X için HTTP isteği | Bir istemci X'e HTTP gönderdi | İç ağ erişimi veya veri sızması |
| İşaretin uygulama yanıtında görünmesi | Veri uygulama akışına yansıdı | Hassas veri açığa çıktı |
| Dakikalar sonra etkileşim | Asenkron işleme olasılığı | Mutlaka yönetici tarayıcısı |

Tablodaki olaylar çalıştırılmış kayıt değildir. Korelasyon için girdi konumu, olay zamanı ve kullanılan benzersiz işaret tutulur; gerçek secret veya üçüncü taraf verisi toplamak bu öğretim amacının parçası değildir.

## Alternatif açıklamaları ayır

Özgün karşıörnekte güvenlik ağ geçidi, mesaj içindeki URL'yi önizlemek için kendisi ister. Başka bir örnekte eğitimci test linkini tarayıcıda açar. Her ikisi de OAST kaydı üretebilir, fakat hedef uygulamanın işleviyle aynı nedensellik değildir. İstemci IP'si de proxy veya resolver nedeniyle tek başına bileşen kimliği sağlamaz. Bunlar kaynak iddiası olarak değil, kanıt tasarımındaki alternatif açıklamalar olarak veriliyor.

Blind injection türü iddia edilecekse yalnız callback değil, girdinin hangi yorumlayıcı yoluyla işlendiği ve ayırıcı kontrol gerekir. Gecikmiş olayda tetikleyen isteğin zamanını korumak, ilgisiz son isteğe yanlış atıf yapılmasını önler. Kanıt yokken etkiyi yükseltmek yerine “işaretle ilişkili dış etkileşim görüldü” gibi dar ifade kullanılır.

<details><summary>Alıştırmalar ve gerekçeli çözümler</summary>

1. DNS var, HTTP yok. HTTP güvenlik duvarı kesin engelledi mi? Hayır; bu bir olasılık, kayıt yalnız DNS aşamasını destekler.
2. Profil resim URL'si beklenen dış istek oluşturdu. Zafiyet kesin mi? Hayır; izin verilen davranış ve aşılan sınır tanımlanmalıdır.
3. Olay çizelgesine testçinin kendi tıklamasını ve ağ geçidi önizlemesini ekle. Bu alternatifleri dışlamadan uygulama kaynaklı etkiyi kesinleştirme; benzersiz işaret yalnız korelasyonu kolaylaştırır.

</details>

Mevcut not: Collaborator ve OAST Testleri (bu derleme dışında)

## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde kamu belge gövdeleri okunarak özgün eğitim sentezi yazıldı. Burp açılmadı; tarama, login, health check veya OAST etkileşimi çalıştırılmadı. Örnekler tasarım ve açıklama amaçlıdır. Yerel ürün sürümü, lisans ve kullanıcı öğrenme durumu bilinmiyor.

- [Burp Collaborator](https://portswigger.net/burp/documentation/collaborator)
- [Burp Collaborator server](https://portswigger.net/burp/documentation/collaborator/server)
- [Typical uses for Burp Collaborator](https://portswigger.net/burp/documentation/collaborator/uses)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/collaborator)
- [portswigger.net](https://portswigger.net/burp/documentation/collaborator/server)
- [portswigger.net](https://portswigger.net/burp/documentation/collaborator/uses)
