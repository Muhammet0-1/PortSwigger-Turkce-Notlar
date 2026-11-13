---
id: ps-b48
title: DAST dağıtımında yönetim sunucusu ile tarama konumunu ayırmak
tur: ders
seviye: orta
on_kosullar:
- B12
- PF04
kaynaklar:
- https://portswigger.net/burp/documentation/dast/setup/cloud
- https://portswigger.net/burp/documentation/dast/setup/self-hosted/which-deployment-option-is-right-for-me
- https://portswigger.net/burp/documentation/dast/setup/self-hosted/ci-driven-no-dashboard
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud, standard/Kubernetes self-hosted ve dashboard’suz CI; birbirinden
  farklı dağıtımlar
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B12](ps-b12.md), [PF04](../temeller/ps-pf04.md)

**Seviye:** orta  
**Edition:** DAST Cloud, standard/Kubernetes self-hosted ve dashboard’suz CI; birbirinden farklı dağıtımlar  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST dağıtımında yönetim sunucusu ile tarama konumunu ayırmak

## Hedef ve ön koşul

[B12 - DAST ekip akışı ve dahili MCP sınırı](ps-b12.md) ve [PF04 - DNS TLS Proxy ve Cache Sınırlarını İzlemek](../temeller/ps-pf04.md) sonrasında Cloud, self-hosted ve dashboard'suz CI seçiminin hangi sorumlulukları değiştirdiğini açıkla. Bu ders bir kurulum önerisi veya kurulu sistem doğrulaması değildir; kullanıcının lisansı, altyapısı ve hesabı bilinmiyor. Hiçbir abonelik açılmadı, kullanıcı davet edilmedi veya container indirilmedi.

## Yönetim yüzeyi taramanın kaynağı değildir

Cloud kurulumunda primary administrator daveti ve instance başlatma, DAST yönetim ortamına erişimi kurar. [Cloud başlangıcı](https://portswigger.net/burp/documentation/dast/setup/cloud). Bu yönetim URL'sine erişmek, her hedef uygulamaya tarama makinesinin erişebildiğini göstermez. Kontrol düzlemi ile scan trafiğinin çıktığı yer ayrı çizilir.

Özgün diyagramı üç kutuyla düşün: ekip tarayıcısı→DAST yönetimi; tarama çalışanı→eğitim uygulaması; sonuç→DAST kaydı. İlk ok çalışıp ikinci ok çalışmıyorsa dashboard açılır ama hedef kapsamı test edilemez. Yönetim erişim hatasıyla hedef firewall hatasını aynı “DAST bozuk” başlığı altında toplamak teşhisi zorlaştırır. Bu kutular kavramsaldır; gerçek ağ bağlantısı yapılmadı.

## Self-hosted seçenekleri aynı işletim modeli değildir

Resmî özet standard dağıtımı fiziksel/sanal Windows veya Linux makinelerle; Kubernetes seçeneğini mevcut Kubernetes/Helm yönetimi ve otomatik ölçekleme ihtiyacıyla ilişkilendirir. İkisi dashboard sağlar. [Dağıtım karşılaştırması](https://portswigger.net/burp/documentation/dast/setup/self-hosted/which-deployment-option-is-right-for-me). “Self-hosted” tek başına sabit makine, Kubernetes veya CI konteyneri davranışını belirtmez.

Özgün ekip modelinde A ekibinin sabit haftalık işi, B ekibinin her build'de kısa ömürlü işi var. Aynı tarama motorunu kullanmaları kaynak ömrü, hata kaydı ve sonuç saklama tasarımını eşitlemez. Seçim tablosuna kim güncelliyor, hangi ağdan çıkıyor, sonuç nerede tutuluyor ve başarısız worker nasıl ayırt ediliyor soruları konur. Bu tablo belirli ürün konfigürasyonunu uygulamak yerine eksik kararları görünür kılar.

## Dashboard olmadan CI farklı bir teslim sınırı taşır

Dashboard'suz seçenek DAST server kurmadan CI içinde Docker üzerinden Scanner kullanır; sonuç JUnit veya Burp XML olarak CI ortamında tutulabilir. YAML başlangıç, scope, scan ayarı ve login bilgilerini tanımlar. [Dashboard'suz model](https://portswigger.net/burp/documentation/dast/setup/self-hosted/ci-driven-no-dashboard). Bu seçenek, dashboard trendleri veya B12'deki dahili MCP varmış gibi anlatılmaz.

Özgün örnekte iki build'in dosyaları aynı isimle üst üste yazılsın. İkinci rapor elde olsa bile birinci koşulun karşılaştırması kaybolur. Burada asıl ihtiyaç, build kimliği ve profilin sonuçla ilişkilendirilmesidir. Dashboard kullanımı bu ilişkiyi farklı şekilde sunabilir; dashboard'suz tasarımda kendi artifact yaşam döngüsü ayrıca planlanır.

## Kurulum başarısını kapsam başarısından ayır

Bir instance'ın açılması, lisansın görünmesi veya container'ın başlaması üç farklı teknik durumdur; hiçbiri login yolunun ve hedef işlevlerinin audit edildiğini tek başına göstermez. Sonraki derslerde site/rol, ayar mirası, network, CI ve sonuç ömrü ayrı işlenir. Böylece yönetim kurulumu “güvenlik testi tamamlandı” cümlesine dönüşmez.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Dashboard açılıyor, hedef tarama bağlantısı kesin çalışır mı? Hayır; yönetim ve worker→hedef yolları farklıdır.
2. Dashboard'suz CI raporu var. MCP ve trend ekranı da var mı? Bu dağıtım için böyle bir çıkarım yapılmaz; teslim CI artifact'ıdır.
3. Üç kutulu modele build kimliği ve sonuç saklama yerini ekle. Hangi bileşenin hatası hangi kanıtı eksiltiyor, ayrı yaz; instance başarısı kapsam başarısına eşitlenmez.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Burp Suite DAST: Cloud](https://portswigger.net/burp/documentation/dast/setup/cloud)
- [Burp Suite DAST deployment methods](https://portswigger.net/burp/documentation/dast/setup/self-hosted/which-deployment-option-is-right-for-me)
- [Burp Suite DAST: CI-driven scans with no dashboard](https://portswigger.net/burp/documentation/dast/setup/self-hosted/ci-driven-no-dashboard)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/setup/cloud)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/setup/self-hosted/which-deployment-option-is-right-for-me)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/setup/self-hosted/ci-driven-no-dashboard)
