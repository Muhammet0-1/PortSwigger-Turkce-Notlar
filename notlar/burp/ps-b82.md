---
id: ps-b82
title: DAST API kimliğinde tanım erişimi token yenileme ve yetki kapsamı
tur: ders
seviye: orta
on_kosullar:
- B80
- PF09A
- PF09B
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/configuring-api-authentication
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve Self-hosted; endpoint auth, yönetim GraphQL API auth ile aynı
  değil
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B80](ps-b80.md), [PF09A](../temeller/ps-pf09a.md), [PF09B](../temeller/ps-pf09b.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve Self-hosted; endpoint auth, yönetim GraphQL API auth ile aynı değil  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST API kimliğinde tanım erişimi token yenileme ve yetki kapsamı

## Hedef ve ön koşul

[B80 - DAST API tanımında dosya URL ve sürüm kapsamını izlemek](ps-b80.md), [PF09A - OAuth ve OIDC Rollerini İşleme Bağlamak](../temeller/ps-pf09a.md) ve [PF09B - JWT Gösterimini Doğrulama ve Yetkiden Ayırmak](../temeller/ps-pf09b.md) sonrasında tanım dosyasına erişen kimlikle uygulama endpoint'ini kullanan kimliği ayır. B53 DAST yönetim API'sinin kimliğini anlatır; burada taranan API için auth girdileri vardır. Doküman Cloud/Self-hosted etiketlidir. Hiç token alınmadı, auth servisine istek gönderilmedi veya credential kaydedilmedi.

## Üç kimlik rolü birbirinin yerine geçmez

Host credentials URL'deki tanımı almak içindir; API authentication scan sırasında endpoint isteklerini kimliklendirir. Basic, Bearer, API key/custom token ve OAuth2 client credentials seçenekleri belgelenmiştir. [Kimlik katmanları](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/configuring-api-authentication#host-credentials-vs-api-authentication).

Özgün kurulumda DAST yönetimini kullanan kişi, tanım sunucusundaki salt okuma hesabı ve kütüphane API'sindeki servis hesabı üç ayrı kimlik olsun. Birinci kişinin dashboard yetkisi, üçüncünün bütün kitaplara erişim izni olduğunu göstermez. İkinci hesap dosyayı indirebilir ama hiçbir işlevi çalıştıramayabilir. Kimlik tablosuna amaç, hedef servis ve beklenen rol yazılır; tek bir “auth tamam” kutusu kullanılmaz.

Sır saklamayan API tanımı şemayı tarif eder, gerçek credential dağıtımı ayrı yürütülür. Kendi eğitim taslağımız `Authorization` mekanizmasını gösterebilir fakat çalışan token içermez. Paylaşılabilir tanım ile kullanılabilir secret aynı artifact'ta tutulursa eğitim notu gereksiz erişim malzemesine dönüşür. Burada yalnız soyut rol ve alan adları vardır.

## Eksik credential kaydı ile eksik test kapsamı bağlantılıdır

Credential'ların tamamı sağlanmadan site kaydedilebilir; eksik auth ile scan da çalıştırılabilir fakat korunan alanlar test edilmeyebilir. [Eksik auth](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/configuring-api-authentication#scanning-with-incomplete-authentication). Bir işin başlaması veya bitmesi, istenen rol kapsamının oluştuğu anlamına gelmez.

Kendi örneğimizde herkesin eriştiği listeleme, üyelere açık ayrıntı ve görevlilere açık düzenleme bulunsun. Anonim koşuda yalnız listeleme başarıyla çalışmış olabilir. “Hiç bulgu çıkmadı” cümlesi bu koşulda üyelik ve görevli alanlarını güvenli ilan etmez. Sonuç defteri beklenen roller ile gerçekten ulaşılmış işlevleri karşılaştırır. Uygun normal işlem kanıtı yoksa negatif güvenlik sonucunun kapsamı dar tutulur.

## Tokenın değeri kadar yenilenme koşulu önemlidir

Dynamic Bearer/custom token için auth isteği, yenileme aralığı ve response içindeki token konumu yapılandırılır. JSON alan yolu veya XML XPath kullanılabilir; konum boşsa bütün body token sayılır. [Dynamic token](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/configuring-api-authentication#configuring-a-dynamic-token-request).

Özgün response modelimiz `sonuc.erisim` alanı ve ayrı `sure` sayısı taşısın. Konumu boş bırakmak bu nesnenin tamamını seçer; yalnız erişim değeri isteyen endpoint için yanlış girdi üretilebilir. HTTP 200 görmek, token çıkarma ve doğru yere yerleştirme adımlarının başarılı olduğunu kanıtlamaz. Her aşamanın beklediği veri türü ayrı yazılır. Auth response hata nesnesi döndürürse bu metnin token sanılmaması için olumlu/olumsuz örnekler gerekir; burada ürün üzerinde böyle bir test yapılmadı.

Sabit yenileme aralığı da mutlak geçerlilik garantisi değildir. Sentetik token 10 dakikalıkken 30 dakikalık yenileme planı arada boşluk bırakabilir. Yenileme hizmeti hata verebilir, saat veya geçerlilik politikası değişebilir, token geri alınabilir. Bu aritmetik düşünce örneği dokümanın “her zaman geçerli” ifadesini evrensel runtime garantisi olarak yorumlamamak içindir.

## OAuth client credentials insan oturumuyla aynı değildir

DAST'ın doğrudan OAuth2 client credentials seçeneği token edinme/yenilemeyi yönetir; token URL, client kimliği/sırrı, scope ve isteğe bağlı gönderim/yenileme ayarları vardır. [OAuth seçeneği](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/configuring-api-authentication#adding-oauth-2-0-client-credentials-authentication).

Özgün servis hesabı yalnız katalog okuma scope'u alsın. Bir öğrencinin sahip olduğu özel kartları düzenleme akışını bu hesabın temsil ettiğini varsaymayız. Access token varlığı rol, tenant ve nesne sahipliğinin hepsini açıklamaz. PF09A/PF09B terimlerini kullanarak tokenı hangi aktör için, hangi audience ve izin beklentisiyle kullandığımızı kaydederiz. Burada gerçek OAuth server veya JWT doğrulaması yoktur.

## Düzenleme izni gözlem izninden farklıdır

Belge auth düzenlemesi için site application login yetkisini ayırır; yalnız view yetkisi ayrıntıları ve credential'ları görebilirken değişiklik yapamaz. [İzin koşulu](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/configuring-api-authentication#editing-or-deleting-authentication-methods). Dolayısıyla “salt okunur” etiketi sırları göremez anlamına otomatik gelmez.

Kendi ekip modelimizde sonuç inceleyen kişiyle auth yöneten kişi ayrıdır. Yeni endpoint seçimi veya tanım URL'si değişikliği aynı iş akışındaki kimlik koşullarını etkileyebilir; kimin düzenleyebildiği kadar hangi sürümde hangi değerlerin etkili olduğu da kaydedilir. Eğitim için gerçek credential ekran görüntüsü gerekmez. Maskelenmiş amaç/rol kaydı, mekanizmayı anlatmak için yeterlidir.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Host credentials doğru, korunan endpoint 401. Tek auth sistemi bozuk mu? İki amaç farklıdır; endpoint credential'ını ve beklenen rolü ayrı incele.
2. Token ömrü 10, yenileme aralığı 30 dakika. Süreklilik garantisi var mı? Yok; en iyi durumda bile aralık boşluğu oluşabilir. Hata/iptal koşulları ayrıca değerlendirilir.
3. Bir view-only kullanıcı auth ayrıntılarını görebiliyor. Etikete dayanarak sır görmediğini söyleyebilir misin? Hayır; belge görünürlük ile düzenleme yetkisini ayırır. Gerçek sır paylaşmadan rol ihtiyacını gözden geçir.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Configuring API authentication](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/configuring-api-authentication)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/configuring-api-authentication)
