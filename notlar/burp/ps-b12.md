---
id: ps-b12
title: DAST ekip akışı ve dahili MCP sınırı
tur: ders
seviye: orta
on_kosullar:
- B01
- B03
- E01
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide
- https://portswigger.net/burp/documentation/dast/user-guide/using-ai/mcp-server
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Lisanslı DAST; MCP için dashboard içeren Cloud/self-hosted
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B01](ps-b01.md), [B03](ps-b03.md), [E01](../genisletme/ps-e01.md)

**Seviye:** orta  
**Edition:** Lisanslı DAST; MCP için dashboard içeren Cloud/self-hosted  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST ekip akışı ve dahili MCP sınırı

## Hedef ve ön koşul

DAST'ın masaüstü araçtan farklı olarak kullanıcı, site, scan ve sonuç ömrünü nasıl yönettiğini öğren; dahili MCP'nin bu yapıda nerede durduğunu açıkla. [B01 - Ürün edition ve çalışma bağlamını seçmek](ps-b01.md), [B03 - Scope kurallarını izin sınırına çevirmek](ps-b03.md) ve [E01 - Masaüstü MCP eklentisinde yetki ve veri köprüsü](../genisletme/ps-e01.md) ön koşuldur. Bu derste DAST hesabı açılmadı, site veya scan oluşturulmadı.

## Çalışma nesneleri

Kullanıcı kimliği kimin işlem yapabileceğini, rol/site izinleri hangi verilere erişebileceğini, site scope'u hangi uygulama URL'lerinin işleme gireceğini, scan configuration ise hangi davranışın kullanılacağını belirler. Bu eksenleri tek “admin misin?” sorusuna indirmek yeterli değildir. [DAST user guide](https://portswigger.net/burp/documentation/dast/user-guide) kullanıcı→site→configuration→scan→sonuç dizisini kurar.

Öğretim için iki takım düşün: A ekibi `/shop/`, B ekibi `/support/` uygulamasını yönetiyor. Rol tasarımı A'nın B sonuçlarını görmesini gerektirmeyebilir. Scope tasarımıysa A'nın scan'inin logout veya üçüncü taraf ödeme sağlayıcısına gitmesini ayrıca sınırlar. Kullanıcı yetkisi ile hedefte güvenlik testi izni birbirinin yerine geçmez.

## Kurulum ile öğrenme ortamını ayır

Cloud ve self-hosted dağıtımlar farklı yönetim sorumlulukları taşır; mevcut hesap bulunmaması belge temelli öğrenmeyi durdurmaz. Önce kâğıt üzerinde site, auth, scan policy ve beklenen sonuç kontrolünü tasarlamak mümkündür. Ama bu taslak gerçek scanner coverage veya login başarısı iddiası değildir.

Kurgusal site kaydı: yalnız `https://example.test/training/`, ayrı düşük yetkili lab hesabı, state değiştiren alanlar değerlendirilmiş, kısa çalışma sınırı, sonuçta bağımsız doğrulanacak bir sentetik bulgu. Aynı yapılandırmayla dönemsel scan karşılaştırması için başlangıç state ve uygulama sürümü de kaydedilmeli; yeni bulgu otomatik olarak yeni zafiyet demek değildir, kapsam/auth değişimi etkili olabilir.

## Dahili MCP neden ayrı bir entegrasyon

[DAST MCP belgesi](https://portswigger.net/burp/documentation/dast/user-guide/using-ai/mcp-server) sunucunun mevcut DAST web server içinde bulunduğunu, dashboard'suz CI-only self-hosted dağıtımında olmadığını belirtir. API user/key ve uyumlu istemci gerekir; istemci hesabın mevcut yetkileriyle çalışır. Transport streamable HTTP, yol `/mcp/v1` olarak belgelenmiştir. Yanlış yol web arayüzü döndürebildiğinden HTTP 200 tek başına MCP başarısı değildir.

Bu entegrasyondaki API anahtarı yetki taşıyan bir sırdır. Örnek dosyada gerçek değer tutulmaz; kullanılan istemcinin desteklediği environment reference mekanizması seçilir. Shell'in değişkeni dosyaya açması ile istemcinin çalışma anında açması farklıdır. Kaynağın belirli istemci için verdiği quoting biçimini bütün istemcilere genel kural diye aktarma.

## Kontrol planı

A ekibi için oluşturulan sentetik API kimliğiyle sadece yetkili site adlarını okuma senaryosu tasarla. Pozitif kontrol A sitesinin listelenmesi; negatif kontrol B sitesinin görünmemesidir. Yanlış URL'nin döndürdüğü HTML ile gerçek MCP yanıtının ayrımı ayrıca kontrol edilir. DAST yeniden başlatılırsa istemci bağlantısının yeniden kurulması gerekebilir; istemcinin otomatik yeniden bağlanmasını varsaymadan durumunu kontrol et. Başarılı bağlantı, scan başlatma veya takvim oluşturma yetkisini kullanma gerekçesi değildir.

AI istemcisinin “tüm siteleri tara” önerisi, bu eğitimdeki okuma işini değiştirmez. Site izinleri ve insanın onayladığı çalışma kapsamı korunur. API/CI ve issue tracker entegrasyonları sonraki derslerin kapsamıdır; burada yalnız iş nesneleri ve MCP yetki sınırı öğretilmiştir.

<details><summary>Alıştırmalar ve çözüm</summary>

1. `/mcp` 200 ve HTML döndü; bağlantı doğrulandı mı? Hayır, belge `/mcp/v1` yolunu ister; transport/protokol yanıtı doğrulanmalıdır.
2. API user yöneticiyle aynı sonuçları görmüyor; doğrudan hata mı? Yetki/rol/site görünürlüğü farklı olabilir; beklenen sözleşmeyle karşılaştır.
3. A/B negatif kontrolünü yaz. Aynı A kimliği, A site görülebilir, B site erişimi reddedilir/gizlenir; gerçek sayısal site kimliği veya anahtar kullanmadan beklenen izin matrisi kaydedilir.

</details>


## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Burp Suite DAST user guide](https://portswigger.net/burp/documentation/dast/user-guide)
- [Connecting your AI client to the MCP server](https://portswigger.net/burp/documentation/dast/user-guide/using-ai/mcp-server)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/using-ai/mcp-server)
