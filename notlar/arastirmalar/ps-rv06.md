---
id: ps-rv06
title: Görev Sürekliliği Hata Etiketi ve Kalıcı Bulgu Kimliğinin Sürüm Sınırları
tur: ders
seviye: orta
on_kosullar:
- B11
- B54
- B55
- RV02
kaynaklar:
- https://portswigger.net/burp/releases/professional-community-2026-7-3
- https://portswigger.net/burp/releases/dast-2026-8
- https://portswigger.net/burp/releases/professional-community-2026-7-2
- https://portswigger.net/burp/releases/professional-community-2026-7-1
- https://portswigger.net/burp/releases/professional-community-2026-7
- https://portswigger.net/burp/releases/dast-2026-5-2
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Desktop 2026.7 EA ve 7.1–7.3 Stable; DAST 2026.5.2/2026.8 Stable
edition: 'AT: Professional; DAST ürün kayıtları ayrıca belirtilir'
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B11](../burp/ps-b11.md), [B54](../burp/ps-b54.md), [B55](../burp/ps-b55.md), [RV02](ps-rv02.md)

**Seviye:** orta  
**Edition:** AT: Professional; DAST ürün kayıtları ayrıca belirtilir  
**Ürün sürümü:** Desktop 2026.7 EA ve 7.1–7.3 Stable; DAST 2026.5.2/2026.8 Stable  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Görev Sürekliliği Hata Etiketi ve Kalıcı Bulgu Kimliğinin Sürüm Sınırları

## Hedef ve önceki bilgi

[Burp AT özerklik scope ve araç çağrısını denetlemek](../burp/ps-b11.md) AT'nin araç izinlerini, [DAST issue durumunda insan kararı kural kapsamı ve geri alma](../burp/ps-b54.md) insan ve scanner kararlarını açıklar. Bu ders bu kullanımı tekrarlamak yerine sürüm değişiminde devam eden bir görevin kimliği, durumu ve görünen hata etiketinin birbirinden nasıl ayrılacağını öğretir. Özgün senaryolar çalışma kayıtlarıdır; ajan çalıştırılmadı ve hiçbir bulgu üretilmedi.

## AT duyurusunda kanal farkı ve ortak içerik

[Desktop 2026.7](https://portswigger.net/burp/releases/professional-community-2026-7) 16 Temmuz Early Adopter, [2026.7.1](https://portswigger.net/burp/releases/professional-community-2026-7-1) 23 Temmuz Stable kaydıdır. AT tanıtımı ve browserın Burp Browser adını alması iki gövdede ortak anlatılır. AT bu duyuruda Professional yeteneğidir; sayfanın Professional/Community başlığı bunu iki edition için eşitlemez. İki tarih iki ayrı AT mekanizması değildir.

Bu tekrarın değeri, beyanın hangi kanalda ne zaman yer aldığını bilmektir. Özgün değişim tablosunda `paket`, `kanal`, `duyurulan özellik`, `yerelde gözlendi mi` ayrı sütunlardır. Stable duyurusu önceki Early Adopter kurulumunun yerinde yükseltildiğini veya kullanıcı hesabının o gün erişim kazandığını kanıtlamaz. Hesapla lisansın ilişkilendirilmesi ürün koşuludur; mevcut kullanıcının hesabı bu çalışmada görülmedi.

## Paket sürümü davranışın bütün girdilerini sabitlemez

Ortak AT duyurusu skills'in otomatik yayımlanıp güncellendiğini ve bunun Burp güncellemesi gerektirmediğini söyler. Buradan aynı paket numarası altında bütün gelecekteki görev adımlarının aynı kalacağı sonucu çıkmaz. Kaynağın deterministik araç vurgusu da ajanın karar dizisinin her koşuda aynı olduğu garantisi olarak genişletilmez.

Özgün yeniden üretim kaydı beş parçalıdır: paket/kanal, görevin amacı, verilen sentetik bağlam, izin tercihleri ve gözlenen araç adımları. Değişebilir bir harici bileşenin sürümü görünmüyorsa bilinmiyor yazılır; hash veya versiyon tahmin edilmez. Aynı amaçla başlatılan iki görevin farklı adım seçmesi, tek başına araçta regresyon bulunduğunu göstermez. Bunun için aynı girdilerle aynı somut araç davranışının farklılaştığı kanıtı gerekir.

## Yeniden başlatma ve yenileme hatası farklıdır

[2026.7.2](https://portswigger.net/burp/releases/professional-community-2026-7-2) 30 Temmuz Stable kaydı AT'nin başlattığı scanlerin Burp yeniden açıldıktan sonra devam edememesi sorununu düzeltir. [2026.7.3](https://portswigger.net/burp/releases/professional-community-2026-7-3) 6 Ağustos Stable kaydı ise session yenilenemediğinde yanlış lisans hatası gösterimini düzeltir. İlki işin sürekliliği, ikincisi hata sınıflandırmasıdır.

Özgün izde görev G, alt iş S ve oturum O vardır. Uygulama yeniden açılınca G'nin listede görünmesi S'nin devam ettiğini göstermez. O'nun yenilenememesi de lisansın süresinin dolduğunu kendiliğinden ispatlamaz. Teşhis kaydı son başarılı adım, yeniden açılma zamanı, beklenen devam durumu ve görünen hatayı ayırır. Bu sınırlı beyanlar “bütün kesintilerden sonra devam garantisi” veya “bütün lisans hataları sahte” biçiminde genellenmez.

## Kalıcı issue kimliği scan gözlemi değildir

[DAST 2026.8](https://portswigger.net/burp/releases/dast-2026-8) 5 Ağustos Stable sürümü scanler arasında kalıcı issue kimliği, geçmiş, ilk/son görülme ve yerleşik retest akışını duyurur. Aynı kayıt Issues listesinde durum/severity düzenlemeleri ve toplu kararları da açıklar. [DAST yeniden test ve trendlerde kaybolan bulgunun anlamı](../burp/ps-b55.md) yeniden testin kanıt sınırını derinleştirir.

Özgün ve ürün iç veri tabanına ait olmayan model:

| Nesne | Örnek kimlik | Temsil ettiği şey |
|---|---|---|
| Uzun ömürlü kayıt | I-7 | İncelenen adayın izleme kimliği |
| Scan gözlemi | O-11 | Belirli zaman ve koşuldaki kanıt |
| İnsan kararı | D-4 | Gerekçeli sınıflandırma |
| Retest görevi | T-9 | Yeni değerlendirme işlemi |

I-7'yi iki scanin göstermesi iki bağımsız açık bulunduğu anlamına gelmez. Aynı kimlik, her gözlemin aynı aktörle veya aynı uygulama sürümünde üretildiğini de garanti etmez. İlk görülme tarihi açığın ilk oluşma tarihi değildir; son görülme tarihi de ortadan kalktığı tarih değildir. Bunlar gözlem geçmişinin sınırlarıdır.

Özgün karşı örnekte I-7 için geçen hafta O-11, bugün O-12 var; arada uygulama ve scope değişmiş. Kimliği korumak yararlıdır, fakat karşılaştırma için her gözlemin koşulunu da korumak gerekir. Bir insanın D-4 ile durum seçmesi T-9'un gerçekten çalıştığı anlamına gelmez. Başka ekrandaki aynı issue görünümü yeni bağımsız kanıt sayılmaz.

## Hata etiketi ile gerçek sonuca dön

[DAST 2026.5.2](https://portswigger.net/burp/releases/dast-2026-5-2) Cloud scanlerinin yanlış failed işaretlenmesini düzelttiğini bildirir. Bu özel hata, geçmişte failed görünen her işin aslında başarılı olduğunu kanıtlamaz. Özgün kontrol sırası: iş başladı mı, hangi aşamaya ulaştı, beklenen artifact var mı, kapsam yeterli mi? Etiketin düzeltildiği sürümü bilmek teşhisi daraltır; eksik artifactı üretmez.

## Alıştırmalar

> **Question:** 1. İki AT görevi aynı paket sürümünde farklı adımlar seçti; kesin regresyon mu?
> Hayır. Bağlam, izin, güncellenebilir skills ve görev kararları ayrılmalıdır. Somut araç girdisi ve gözlenen davranış karşılaştırılmadan neden belirlenmez.

> **Question:** 2. I-7 üç scan ekranında görünüyor; üç açık mı?
> Kalıcı kimlik aynı adayın birden fazla gözlemini bağlıyor olabilir. Kayıt sayısı ile bağımsız bulgu sayısı ayrıdır; gözlem koşulları ayrıca okunur.

> **Question:** 3. Eski sürüm lisans hatası gösterdi; hesabın lisanssız olduğunu yazar mısın?
> Yalnız etiketten çıkarılamaz. 2026.7.3 belirli session-refresh hata yolunu açıklar; gerçek hesap durumu bu çalışmada bilinmiyor kalır.

## Kaynak ve doğrulama sınırı

30 Ekim 2026 tarihinde belirtilen kamu sürüm gövdeleri gerçekten okundu. Bağlı ürün belgeleri, Chromium notları, paketler ve kurulum dosyaları bu partide okunmuş/kurulmuş sayılmadı. Örnekler özgün masa başı modelleridir; ürün çıktısı veya çalıştırılmış regresyon testi değildir. Burp/DAST açılmadı, tarama veya login yapılmadı, yapılandırma değiştirilmedi. Kullanıcının kurulu sürümü, lisansı, hesabı ve öğrenme durumu bilinmiyor. Sayfanın anonim indirme arayüzü bu durumların kanıtı değildir.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-7-3)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-8)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-7-2)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-7-1)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-7)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-5-2)
