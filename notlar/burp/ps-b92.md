---
id: ps-b92
title: ServiceNow bağlantısında yeşil kontrol ile etkili yetkiyi ayırmak
tur: ders
seviye: orta
on_kosullar:
- B49
- B82
- B88
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow
- https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/preparing-servicenow
- https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/connecting-servicenow
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B49](ps-b49.md), [B82](ps-b82.md), [B88](ps-b88.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# ServiceNow bağlantısında yeşil kontrol ile etkili yetkiyi ayırmak

## Hedef ve ön koşul

[B49 - DAST kullanıcı grup rol ve site izinlerini birlikte modellemek](ps-b49.md), [B82 - DAST API kimliğinde tanım erişimi token yenileme ve yetki kapsamı](ps-b82.md) ve [B88 - DAST Jira bağlantısında hesap yetkisi ve ticket şemasını ayırmak](ps-b88.md) sonrasında ServiceNow kimliği, bağlantı kontrolü ve kayıt üretme yetkisinin farklı olduğunu açıklayabil. Cloud/Self-hosted kamu belgeleri incelendi. ServiceNow hesabı/rolü/token'ı oluşturulmadı; bütün senaryolar özgün masa başı modelleridir.

## Connection action ve trigger üç ayrı nesnedir

ServiceNow entegrasyonu bağlantı üzerinden kayıt açar; hedef ve alanları action, otomatik koşulu trigger belirler. [Entegrasyon ailesi](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow). Öğrenme modelinde bağlantı kimlik ve adres, action veri sözleşmesi, trigger zaman/koşul kararıdır.

Özgün çizimde tek bağlantının altında “Destek ekibine olay” ve “Platform ekibine iş” adlı iki action olsun. Aynı dış kullanıcı adına yazmaları iki kaydın aynı tabloya veya aynı alıcıya gideceğini göstermez. Trigger eklenmemiş action'ın varlığı da otomatik üretim kanıtı değildir. Bu üç nesneyi tek “ServiceNow açık” kutusuna indirgemek hangi ayarın sonucu etkilediğini gizler.

## Kimlik kabulü yetkilerin tamamını ölçmez

Belgeye göre hiçbir rolü olmayan kullanıcıda bağlantı kontrolü geçebilir. Action kurmak için itil, personalize_dictionary ve personalize_choices rolleri farklı okuma/alan/seçenek işlevlerini sağlar; custom tabloda read/create erişimi ayrıca gerekir. [Kullanıcı hazırlığı](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/preparing-servicenow#creating-the-integration-user).

Özgün örnekte bağlantı yeşil, tablo seçiliyor ama assignment group araması boş olsun. “Bu sistemde hiç ekip yok” sonucundan önce sorgunun hangi kimlikle ve hangi izinle yapıldığı değerlendirilir. Boş liste gerçek boş küme veya erişim sınırı olabilir. Bu ayrım sıradan veri kalitesi hatası gibi görünen bir sorunun yanlış proje yönlendirmesine dönüşmesini engeller.

Kontrol defterini küçük tut: beklenen aktör, beklenen tablo, okunması gereken metadata ve yapılacak yazma. Her hücre için kanıt ayrı olmalıdır. Kullanıcının varlığı, tabloyu okuyabilmesi ve doğru değerlerle ticket oluşturabilmesi farklı olumlu kontrollerdir. Burada bu kontroller tasarlandı; ürün üzerinde uygulanmadı.

## OAuth uygulama kullanıcısı son işlemin kimliğidir

Basic için snc_basic_auth_api_access rolü veya instance koşullarına bağlı web-service-only alternatifi bulunur. OAuth client credentials Washington DC ve sonrasında desteklenir; application user entegrasyon kimliğidir, Table API erişimi gerekir. Browser login isteyen OAuth ve password grant bu connector'da sunulmaz. [Hazırlık](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/preparing-servicenow#setting-up-oauth-client-credentials), [seçenekler](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/connecting-servicenow#choosing-an-authentication-option).

Özgün ekipte OAuth client etiketinin “inceleme” olması application user'ın doğru kişi/servis olduğunu göstermez. Credential kabul edilip farklı aktör adına yazma ihtimali kimlik eşlemesiyle araştırılır. DAST yönetim kullanıcısı, OAuth client ve ServiceNow application user üç farklı isim olabilir. Değişmeyen görünür client adı, alttaki rol ve politika kararlarının değişmediğine garanti vermez.

Kaynak OAuth için access token'ı gerektiğinde edinme ile saklanan client ID/secret'ı ayırır. Kısa ömürlü access token, uzun ömürlü entegrasyon credential'ının yok olduğu anlamına gelmez. Eğitim notlarında credential değerini değil hangi aşamada kullanıldığını kaydetmek bu modeli anlatmaya yeterlidir.

## Görüntüleme bazı ağ kontrollerini tetikler

Authentication adımında Next, kaydetme ve bağlantı listesi açılışı bağlantı denetimi yapar. Bu nedenle ayar sayfasını okumak her durumda yalnız yerel cache okuması değildir. Cloud yalnız public HTTPS ve allow-list koşuluyla çalışır; belgede *.service-now.com ve *.servicenowservices.com yer alır. Self-hosted ağın ulaşabildiği instance'ı kullanabilir. [Kontroller ve ağ](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/connecting-servicenow#checking-the-connection).

Özgün tanı modelinde adres hatası, credential reddi ve tablo yetki reddi ayrı katmanlardır. Tek hata mesajı birden fazla nedenle üretilebilir; yalnız metinden kesin kök neden seçme. Kayıt; ürün sürümü, bağlantı türü, hangi aşamada ret görüldüğü ve gizlenmiş neden bilgisini içerir. Sorun değişikliği ancak aynı koşullarda olumlu kontrolü de geri getiriyorsa anlamlıdır.

Bu ders taranan uygulamanın login'ini doğrulamaz. ServiceNow'a yazabilmek yalnız sonuçların yönlendirildiği sistemle ilgilidir; hedef scan kapsamı ve zafiyet doğrulaması başka kayıtlarda kalır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Connection yeşil fakat action kurulamıyor. Rol kontrolü gereksiz mi? Hayır; kimlik kabulü alan/tercih/tablo erişimini ölçmeyebilir.
2. OAuth client adı doğru. Ticket'ı üreten kullanıcı da doğru mu? Application user eşlemesi ayrıca gerekir; ad niyeti temsil eder.
3. Üç kutulu çizime “grup araması boş” olayını yerleştir. Bağlantı kimliği ve metadata erişimiyle başla; hedef uygulamadaki scanner sonucunu bu boşluğa neden sayma.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Integrating Burp Suite DAST with ServiceNow](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow)
- [Preparing ServiceNow for Burp Suite DAST](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/preparing-servicenow)
- [Connecting Burp Suite DAST to ServiceNow](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/connecting-servicenow)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/preparing-servicenow)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/connecting-servicenow)
