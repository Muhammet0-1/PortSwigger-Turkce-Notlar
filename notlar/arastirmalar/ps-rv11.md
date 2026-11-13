---
id: ps-rv11
title: API Tanımı Güncelleme Politikasında Kapsam ve Etkin Kontrolleri Ayırmak
tur: ders
seviye: orta
on_kosullar:
- RV07
- B78
- B50
- B53
kaynaklar:
- https://portswigger.net/burp/releases/dast-2026-4
- https://portswigger.net/burp/releases/dast-2026-3
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: DAST 2026.3 Stable — 7 Nisan; 2026.4 Stable — 22 Nisan 2026
edition: DAST; release beyanları ve güncel belge bağlantıları ayrı
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [RV07](ps-rv07.md), [B78](../burp/ps-b78.md), [B50](../burp/ps-b50.md), [B53](../burp/ps-b53.md)

**Seviye:** orta  
**Edition:** DAST; release beyanları ve güncel belge bağlantıları ayrı  
**Ürün sürümü:** DAST 2026.3 Stable — 7 Nisan; 2026.4 Stable — 22 Nisan 2026  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# API Tanımı Güncelleme Politikasında Kapsam ve Etkin Kontrolleri Ayırmak

## Hedef ve kronoloji

[API Keşfi Otomatik Eşitleme ve CI Artifactında Kapsamı Korumak](ps-rv07.md) auto-sync yöntem seçiminin ve API artifactının kapsam üzerindeki etkisini açıklar. Burada o mekanizmanın öncesindeki iki değişim vardır: [DAST 2026.3](https://portswigger.net/burp/releases/dast-2026-3) 7 Nisan Stable keşif kanallarını, [DAST 2026.4](https://portswigger.net/burp/releases/dast-2026-4) 22 Nisan Stable gelecekteki tanım güncellemelerini ele alma tercihini ekler. Bir APIyi ilk eklemekle daha sonra değişen tanımı uygulamak aynı karar değildir.

## Keşfin kaynağı ile uygulama yetkisi ayrılır

2026.3 Amazon API Gateway bağlantıları ve GraphQL üzerinden özel discovery entegrasyonlarıyla tanımların API Findera taşınmasını duyurur. Bu beyan tanımın geldiği kanalı genişletir; bulunan her APIyi yetkili hedefe dönüştürmez. Bulut veya GraphQL çağrısı bu görevde yapılmadı.

Özgün kurum modelinde A deposu geliştirme, B kataloğu hazırlık ortamının tanımlarını taşısın. İki tanım aynı API adını kullansa bile kaynak kimliği, ortam ve hedef adresi ayrı kaydedilir. İçe alınan son kopyanın eski siteye uygulanması yanlış ortama yönelme doğurabilir. Bu, doğrulanmış ürün hatası değil, tanım yaşam döngüsünde korunması gereken ilişkiyi gösteren özgün örnektir.

Kaynak kökeni incelemeyi kolaylaştırır; bir tanım dosyasına güvenmek ile uygulamadaki yetkilendirmeye güvenmek farklıdır. [DAST API kimliğinde GraphQL yetkisi ve anahtar yaşam döngüsü](../burp/ps-b53.md) API kimliği ve yetkisini açıklar. Tanımın listede görünmesi henüz işlevsel bağlantı, login veya audit kanıtı değildir.

## İnceleme kuyruğu ile otomatik uygulama farklı durumlar

2026.4 API Finderda değişiklikler için iki tercih tanımlar: önce inceleyip elle güncellemek veya yeni tanımı otomatik uygulamak. İki tercih güncelleme kararının zamanını değiştirir; yeni tanımın iş etkisini ortadan kaldırmaz.

Özgün örnekte D1 tanımı yalnız ders kartlarını içeriyor, D2 bir yönetim operationı ekliyor olsun. Bildirim gelmesi, D2nin etkin siteye işlendiği anlamına gelmez. Otomatik uygulama seçilmesi de her yeni operationın site scope'u ve yöntem seçiminde etkin olacağını tek başına söylemez. Tanım sürümü, güncelleme tercihi, uygulanan değişiklik ve etkin kapsam ayrı satırlar olmalıdır.

| Aşama | Sentetik kayıt | Karıştırılmaması gereken sonuç |
|---|---|---|
| Keşfedildi | D2 bulundu | Site D2ye geçti |
| İnceleme bekliyor | Fark incelenmedi | Fark önemsiz |
| Uygulandı | Site tanımı D2 oldu | Her operation çalıştırıldı |
| Etkin kapsam | İzinli alt küme belirlendi | Audit başarılı bitti |

Bu tablo UI durum adlarını taklit etmez; öğrencinin kanıt defteri için tasarlanmıştır. Otomatik seçeneğin varlığını kullanıcının onayı yerine koymayız. Bu görev site, entegrasyon veya güncelleme tercihi değiştirmedi.

## Yeni scope yeteneği mevcut ayarın doğru olduğunu göstermez

2026.4 URL bileşenleri üstünden regex tabanlı advanced scope ekler. [DAST başlangıç URLsi ile etkin tarama kapsamını ayırmak](../burp/ps-b78.md) güncel matcher sözleşmesini açıklar; burada regex kurallarını yeniden yazmıyoruz. Release, eski tüm sitelerin nasıl taşındığı veya mevcut kullanıcı ayarının güvenli biçimde dönüştüğü hakkında ayrıntı vermez.

Özgün geçiş defterinde yetkili URL kümesi Y, tanımdan gelen candidate kümesi D ve etkin scope S olsun. İstenen adaylar ancak aynı bağlamda anlamlı kesişimle ifade edilebilir. Bir özelliğin adı Advanced olduğu için S'nin Y'den daha dar olduğu varsayılamaz. Etkin kapsamı temsil eden pozitif ve negatif örnekler önceki notta olduğu gibi ayrı tutulur.

Bu model bir ürün matcherı değildir; query, port veya regex seçeneklerinin gerçek davranışı için B78 kaynağına dönülür. Burada yeni nokta, tanım güncelleme politikasıyla scope kuralının farklı zamanlarda değişebileceğidir. İki scan karşılaştırılırken yalnız tanım hashini aynı tutmak yeterli olmayabilir; kural ve yöntem tercihi de kaydedilir.

## Birleşen configler beklenenden fazla check açabilir

2026.3 belirli scan configuration yığınlarında amaçlanandan fazla checkin etkinleşmesi sorununu düzelttiğini bildirir. [DAST site ağacında ayar mirası ve etkin yapılandırma](../burp/ps-b50.md) güncel birleşim kurallarını, [Bayt Ayar ve Duyuru Sınırında Sürüm Kanıtını Korumak](ps-rv08.md) kaydedilmiş ayar ile yürütülen check ayrımını açıklar. Release bütün hatalı birleşimleri veya dahili algoritmayı listelemez.

Özgün modelde amaçlanan kontrol kümesi I, gözlenen etkin küme O olsun. İnceleme yalnız I içindeki öğelerin varlığına bakarsa O dışında kalan fazladan kontrolleri kaçırır. İki yönlü karşılaştırma gerekir: eksikler `I - O`, beklenmeyenler `O - I`. Bu, ağsız bir küme düşünme alıştırmasıdır; gerçek check adı veya hedef eylemi içermez.

Örneğin I={C1,C2}, O={C1,C2,C3} ise bütün beklenenler var diye “eşit” sonucu verilemez. Fazladan C3ün gerçekten çalıştığı da yalnız ayar listesinden çıkmaz; etkin ayar ve eylem izi ayrı değerlendirilir. İyileştirilmiş bir sürüm bu incelemenin yerini almaz.

## Alıştırmalar

> **Question:** 1. D2 için bildirim geldi. Site artık D2 mi?
> İnceleme tercihi ve uygulama durumu bilinmeden söylenemez. Keşif ile uygulama farklı aşamalardır.

> **Question:** 2. D2 otomatik uygulandı; bütün yeni operationlar tarandı mı?
> Hayır. Yöntem, scope, auth ve gerçek çalışma ayrı sınırlardır. RV07 bu alt kümeleri tamamlar.

> **Question:** 3. I={C1,C2}, O={C1,C2,C3}. Olumlu kontrol yeterli mi?
> Hayır. I-O boş olsa da O-I={C3}. Fazla kapsamı bulmak için iki yönlü fark gerekir; bu hesap ürün testi değildir.

## Okuma ve doğrulama sınırı

30 Ekim 2026 tarihinde belirtilen resmî release gövdeleri okundu. Kaynağın yayımlanma tarihi ile bu okuma tarihi farklıdır. Bağlı paket, browser notu, API veya kurulum rehberi bu partide okunmuş/çalıştırılmış sayılmadı. Özgün senaryolar açıklama amaçlıdır; runtime deneyi, Burp kurulumu, extension yükleme, tarama veya gerçek login yok. Kullanıcının kurulu sürümü, editionı, lisansı ve hesap durumu bilinmiyor. Anonim indirme ekranının lisans mesajı kullanıcı durumuna aktarılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-4)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-3)
