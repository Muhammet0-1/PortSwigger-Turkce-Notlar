---
id: ps-b23
title: Scanner görevini crawl audit ve izin kapsamına ayırmak
tur: ders
seviye: orta
on_kosullar:
- B03
- B09
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/scanner
- https://portswigger.net/burp/documentation/scanner/auditing
- https://portswigger.net/burp/documentation/desktop/running-scans/setting-pro-scope
- https://portswigger.net/burp/documentation/desktop/running-scans/webapp-scans/full-crawl-and-audit
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Professional / DAST; masaüstü UI adımları Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B03](ps-b03.md), [B09](ps-b09.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Professional / DAST; masaüstü UI adımları Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Scanner görevini crawl audit ve izin kapsamına ayırmak

## Öğrenme hedefi ve çalışma koşulu

[B03 - Scope kurallarını izin sınırına çevirmek](ps-b03.md) ve [B09 - Logger ile araç trafiği ve kayıt sınırını doğrulamak](ps-b09.md) sonrasında bir taramanın hangi aşamada trafik ürettiğini, başlangıç URL'sinin neyi seçtiğini ve sonuçların nerede görüleceğini açıklayabil. Scanner Professional ve DAST özelliğidir; aşağıdaki masaüstü launcher alanları Professional içindir. Community başlıklı ortak gezinme menüsü Scanner lisansı sağlamaz.

## Keşfetmek de uygulamayla etkileşmektir

Crawl, gezinme yollarını keşfeder; audit, eldeki istekleri güvenlik kontrollerine taşır. Crawl bağlantı izleyebilir ve form gönderebilir. Dolayısıyla yalnız crawl seçmek “pasif trafik okuma” anlamına gelmez. [Scanner modeli](https://portswigger.net/burp/documentation/scanner#how-do-scans-work).

Passive audit mevcut mesajları incelerken ek/değiştirilmiş istek göndermez; active audit değiştirilmiş istekler üretir. JavaScript analizi ayrıca bir audit bileşenidir. Varsayılan paralellikte crawl bitmeden audit başlayabilir. Bu ayrımlar bütün görevin ağsız olduğu sonucunu vermez. [Audit aşamaları](https://portswigger.net/burp/documentation/scanner/auditing#audit-phases).

```mermaid
flowchart LR
 A[İzin ve test tasarımı] --> B[Başlangıç ve kapsam]
 B --> C[Crawl: yollar ve durumlar]
 C --> D[Audit: seçilmiş kontroller]
 D --> E[Aday bulgu ve kanıt incelemesi]
```

Şema kavramsal bağımlılığı gösterir; C ve D'nin mutlaka ardışık tamamlandığını söylemez. Bir ekranda ilerleme yüzdesi yükselirken diğer aşama başlamış olabilir.

## Başlangıç adresi ile sınır aynı nesne değildir

Professional varsayılan crawl kapsamını başlangıç URL'sindeki son slash'a göre kurar. `https://egitim.invalid/app/team` ile `/app/team/` aynı sınırı üretmez: ilkinde dizin `/app/`, ikincisinde `/app/team/` olur. Detailed scope ile açık sınır seçilebilir. Protokol seçimi de önemlidir: iki protokol seçeneği, URL'de yalnız HTTPS yazsa bile HTTP'yi kapsayabilir. [Scan scope](https://portswigger.net/burp/documentation/desktop/running-scans/setting-pro-scope).

Bu `.invalid` adresler taslak içindir, hiçbirine bağlanılmadı. İzin belgesi yalnız `/app/team/` diyor olsun. Sondaki slash'ı unutmak komşu `/app/billing/` işlevini teknik olarak crawl kapsamına katabilir; araç seçimi kullanıcı iznini genişletmez. Tasarım incelemesinde izinli prefix, launcher prefix ve protokol ayrı sütunlara yazılır.

## İzolasyon bir görüntüleme sınırıdır

Run isolated scan sonuçları ortak Site map, Crawl paths ve All issues görünümüne taşımaz; task üzerinden incelenir. Bu seçenek ağ izolasyonu ya da zararsız deneme ortamı değildir. Aynı gerçek uygulamaya istek gönderildiğinde işlem etkisi yine gerçek olabilir. Ayrı task, ayrı veri görünümü sağlar; güvenli test ortamı başka bir karardır.

Kaynakta resource pool görevlerin ağ kotasını paylaşır. Eşzamanlılık ve istek hızı farklı ölçülerdir; iki istek paralel sınırı, dakikada iki istek sınırı değildir. [Tam tarama yapılandırması](https://portswigger.net/burp/documentation/desktop/running-scans/webapp-scans/full-crawl-and-audit#step-6-select-a-resource-pool-optional).

## Sentetik inceleme ve alıştırmalar

Özgün örnekte yalnız ürün okuma izinli, sipariş formu dışarıda olsun. Başlangıç sayfasında sipariş bağlantısı bulunduğunda “yalnız keşif” gerekçesiyle formu göndermek uygun kapsam çıkarımı değildir. Taslakta URL sınırı yanında state değiştiren eylemler ve kaynak bütçesi de açık bırakılmamalıdır. Bu bir çalıştırma talimatı değil, yapılandırma inceleme görevidir.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Passive audit seçilen görev önce crawl yaptı. Hiç istek gitmedi denebilir mi? Hayır; audit çeşidi önceki keşfin trafiğini ortadan kaldırmaz.
2. `/app/team` yalnız team dizinini sınırlar mı? Hayır; varsayılan son-slash kuralıyla üst `/app/` dizini çıkar. Açık kapsam ve doğru slash kontrol edilir.
3. Başlangıç, izinli prefix, protokol, crawl eylemleri, pool ve görünüm sütunlarından oluşan taslak yaz. Son sütunda isolated seçmek, önceki beş sütundaki hataları düzeltmez; ayrı sorumlulukları görünür kılar.

</details>

Mevcut not: Burp Scanner Crawler ve Dashboard (bu derleme dışında)

## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde kamu belge gövdeleri okunarak özgün eğitim sentezi yazıldı. Burp açılmadı; tarama, login, health check veya OAST etkileşimi çalıştırılmadı. Örnekler tasarım ve açıklama amaçlıdır. Yerel ürün sürümü, lisans ve kullanıcı öğrenme durumu bilinmiyor.

- [Burp Scanner](https://portswigger.net/burp/documentation/scanner)
- [Auditing](https://portswigger.net/burp/documentation/scanner/auditing)
- [Setting the scan scope in Burp Suite Professional](https://portswigger.net/burp/documentation/desktop/running-scans/setting-pro-scope)
- [Running a full crawl and audit](https://portswigger.net/burp/documentation/desktop/running-scans/webapp-scans/full-crawl-and-audit)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/scanner)
- [portswigger.net](https://portswigger.net/burp/documentation/scanner/auditing)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/running-scans/setting-pro-scope)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/running-scans/webapp-scans/full-crawl-and-audit)
