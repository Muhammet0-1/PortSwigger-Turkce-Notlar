---
id: ps-rv03
title: DAST Sürümünde API Tanımı Auth Desteği ve Tarama Kapsamı
tur: ders
seviye: orta
on_kosullar:
- PF09
- B50
- B52
- PF10
kaynaklar:
- https://portswigger.net/burp/releases/dast-2026-10-3
- https://portswigger.net/burp/releases/dast-2026-10-2
- https://portswigger.net/burp/releases/dast-2026-10
- https://portswigger.net/burp/releases/dast-2026-9
- https://portswigger.net/burp/releases/dast-2026-8-2
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: DAST 2026.8.2, 2026.9, 2026.10, 2026.10.2/3
edition: Burp Suite DAST
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF09](../temeller/ps-pf09.md), [B50](../burp/ps-b50.md), [B52](../burp/ps-b52.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Burp Suite DAST  
**Ürün sürümü:** DAST 2026.8.2, 2026.9, 2026.10, 2026.10.2/3  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST Sürümünde API Tanımı Auth Desteği ve Tarama Kapsamı

## Hedef ve ön bilgi

Bir API tanımının kabul edilmesi, bütün endpointlerin etkin olması, kimlik doğrulamanın çalışması ve sonuçların yeterli kapsam taşıması aynı durum değildir. [DAST site ağacında ayar mirası ve etkin yapılandırma](../burp/ps-b50.md) ve [DAST CI entegrasyonlarında çalışan konumu ve site kimliği](../burp/ps-b52.md) ile PF09 bu dersin temelidir. Aşağıdaki örnekler tanım dosyası ve sonuç modeli üzerinde düşünme alıştırmasıdır; DAST taraması başlatılmadı.

## DAST 2026.10.3 içeaktarma sınırı

[2026.10.3](https://portswigger.net/burp/releases/dast-2026-10-3) Burp XML/HAR üzerinden API sitesi oluşturmayı ve bu biçimlerin API Finder tarafından tanınmasını ekler. Dosyadaki istekler gözden geçirilebilir endpointler olur. HAR statik varlıkları başlangıçta kapalıdır; sync sırasında bulunan statik varlıklar da kapalı kalır. Bu bilgi, dosyadaki her satırın otomatik tarandığı varsayımını düzeltir.

Özgün envanterde bir HAR üç API isteği, iki resim ve bir script içersin. `dosyada 6 istek`, `çıkarılan 6 endpoint`, `etkin 3 API endpointi` farklı sayaçlardır. İçeaktarma başarılı yazması bu sayıların eşitliğini gerektirmez. Gözden geçirmede her endpointin neden açık/kapalı olduğu, aktör bağlamı ve hedef ortamı ayrı kaydedilir. Bir browser artifactı gerçek cookie veya kişisel veri taşıyabilir; öğrenme örneğinde sentetik veri kullanılması içeaktarma yetkisinden bağımsız bir veri minimizasyonu kararıdır.

## Auth adı ile destek ve token kaynağı ayrı

Aynı sürüm, tanımdaki auth şemalarını adlarıyla gösterir; Digest/NTLM/AWS Signature Version 4 gibi henüz tarama desteği olmayan adlar da listelenebilir. OAuth authorization-code/implicit ve OIDC için bearer token sağlama yolu açıklanır; mevcut sitelerin kayıtlı auth ayarları korunur. Listeleme, her flowun araç tarafından baştan sona otomatik yürütüldüğü anlamına gelmez.

Bu ayrım Desktop için Digest desteği duyurusuyla karıştırılmamalıdır. Farklı ürün ve sürüm sözleşmeleri vardır. Özgün kontrol tablosu:

| Soru | Ayrı tutulacak kanıt |
|---|---|
| Tanım ne istiyor? | Şema adı ve ilgili operation |
| Araç ne destekliyor? | İlgili DAST sürümünün beyanı |
| Credential nereden geliyor? | Güvenilir üretim/yenileme akışı; değeri kaydetmeden |
| İstek kabul ediliyor mu? | Doğru aktör ve yetkiyle alınan sonuç |
| Süre dolunca ne oluyor? | Yenileme veya açık başarısızlık davranışı |

Token alanına metin girmek kimlik doğrulama sürecinin doğruluğunu ispatlamaz. Bu görev token üretmedi, sağlamadı veya saklamadı.

## GraphQL SDL dosyası endpoint değildir

2026.10.3 hata mesajı, SDL şeması sunan URL ile introspection yapılacak gerçek GraphQL endpointini ayırır. Özgün kitaplıkta `schema.graphql` dosyasını gösteren sayfa ile sorgu alan servis farklı nesnelerdir. Tanım biçimi doğru olsa bile yanlış adres seçilirse veri akışı yanlış yere gider. Bu ders introspection çağrısı yapmaz; neyin tanım, neyin çalışan işlem adresi olduğunun kayda geçirilmesini öğretir.

2026.8.2'nin büyük introspection yanıtlarına ilişkin düzeltmesi, küçük bir şemanın açılmasının bütün büyük şemalar için garanti olmadığını ayrıca gösterir. Dosya boyutu/tür sınırları ile gerçek API yetki kontrolünü tek bir “GraphQL destekli” etiketine sıkıştırma.

## Şema genişliği ve korunan eski ayar

[DAST 2026.10.2](https://portswigger.net/burp/releases/dast-2026-10-2) SOAP için nested/inherited alanlar, XML attribute ve headerları ile ek XSD türlerine uzanan kapsamı anlatır. WSDLdeki izinli değerler/default/limitler girdi adaylarına dönüşebilir; mevcut SOAP sitelerinin saklanan endpoint ve ayarları korunur. [2026.10](https://portswigger.net/burp/releases/dast-2026-10) ise OpenAPI path başlangıcı/büyük sayı sınırları ve kullanılamayan WSDL adresleriyle ilgili düzeltmeler bildirir.

Özgün şema incelemesinde `sipariş.adres.postaKodu` nested alanı ile SOAP headerındaki işlem kimliği farklı giriş noktalarıdır. Birinin tanınması diğerinin işlendiği kanıtı değildir. Sürüm güncellendi diye eski site kaydının bütün yeni çıkarım seçeneklerini kendiliğinden kapsadığını varsaymak da yanlış olabilir. Korunan ayar ile yeni siteye yapılan çıkarım iki ayrı karşılaştırmadır. Hangi tanım hashinin hangi endpoint listesine dönüştüğü gözlenmedikçe “aynı API yeniden tarandı” yorumu eksik kalır.

## Reddedilen kapsam ile eksik çalışma ayrımı

2026.10.2 advanced scope içinde bütün hostları kapsayan in-scope kurallarını reddeder; mevcut böyle kuralı olan site scaninin açıklamayla başarısız olacağını belirtir. Bu, hedef uygulamada zafiyet kalmadığı sonucu değildir. Aynı kayıt crawl başarısızlığında zaten toplanmış içeriğin auditinin korunması, bellek baskısı altında worker azaltımı ve daha doğru hata sınıflandırması bildirir. 2026.10 HTTP/2 bağlantı kapanmasında yarıda kalan istekler için retry davranışını açıklar.

Özgün sonuç kaydında `başlatılamadı`, `crawl kısmi`, `audit gerçekleşti`, `girdi gönderilmedi`, `kanıt var` alanlarını tek bir başarılı/başarısız booleanına indirme. Bir negatif sonucun anlamı hangi aşamaya ulaşıldığına bağlıdır. Daha az bulgu sayısı, kapsam daraldığı için de oluşabilir. Bellek iyileşmesi beyanı ölçülmüş performans kazancı olarak bu çalışmaya yazılmaz.

## Düzeltme duyurusu doğrulama yerine geçmez

2026.10.2 çıplak JSON string tokendaki tırnakların gönderilmesini ve belirli nosniff/content-type koşulundaki yanlış XSS raporlamasını düzelttiğini söyler. [DAST 2026.9](https://portswigger.net/burp/releases/dast-2026-9) geçerli client sertifikasının scan confige eklenirken reddedilmesine ilişkin düzeltme bildirir. Bu kayıtlar teşhis adayını daraltır; tüm auth hatalarını veya XSS sonuçlarını otomatik açıklamaz.

## Alıştırmalar

> **Question:** 1. HAR 40 istek içeriyor; rapor 25 endpoint gösteriyor. Kesin parser hatası mı?
> Hayır. Çıkarım, etkinlik, static sınıflandırması ve gözlenen sayı tanımları karşılaştırılmalıdır. Yalnız toplamdan neden çıkarılamaz.

> **Question:** 2. Auth listesinde Digest görünüyor; tarama desteği var mı?
> Bu sürümde listede desteklenmeyen şemalar da bulunabilir. Adın görünmesi, uygulanan auth mekanizmasının kanıtı değildir.

> **Question:** 3. Eski geniş scope kuralı yüzünden scan başlamadı; sıfır bulgu mu?
> Hayır. Başlatma/kapsam reddi olarak kaydedilir. İncelenmeyen hedef güvenli sayılmaz.

## Doğrulama ve devam sınırı

Bu ders kamu sürüm gövdelerinin 30 Ekim 2026 okumasına dayanır. Kurulum, güncelleme, Burp/DAST çalıştırma veya canlı hedef testi yapılmadı. Temsilî tablolar özgün değerlendirme taslaklarıdır; gözlenen ürün çıktısı değildir. Kurulu sürüm, lisans ve kullanıcı ilerlemesi bilinmiyor. Sürüm sayfasındaki indirme/lisans arayüzünün anonim mesajı kullanıcının lisans durumu sayılmaz. Bağlı Chromium belgeleri ve release dışı şemalar bu okumanın tamamıymış gibi işaretlenmedi.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-10-3)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-10-2)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-10)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-9)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-8-2)
