---
id: ps-rv10
title: Kurulum Güncelleme Keşfi ve Etkin Ayar Geçişini Kanıtlamak
tur: ders
seviye: orta
on_kosullar:
- RV01
- RV05
- E03
kaynaklar:
- https://portswigger.net/burp/releases/professional-community-2026-4-2
- https://portswigger.net/burp/releases/professional-community-2026-4-1
- https://portswigger.net/burp/releases/professional-community-2026-4
- https://portswigger.net/burp/releases/professional-community-2026-3-3
- https://portswigger.net/burp/releases/dast-2026-3-1
- https://portswigger.net/burp/releases/professional-community-2026-3-1
- https://portswigger.net/burp/releases/professional-community-2026-2-4
- https://portswigger.net/burp/releases/professional-community-edition-2026-2-3
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Desktop 2026.2.3–2026.4.2 kayıtları; EA/Stable ayrımı metinde; DAST 2026.3.1
  Stable
edition: Desktop Professional/Community ve DAST update keşfi ayrı
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [RV01](ps-rv01.md), [RV05](ps-rv05.md), [E03](../genisletme/ps-e03.md)

**Seviye:** orta  
**Edition:** Desktop Professional/Community ve DAST update keşfi ayrı  
**Ürün sürümü:** Desktop 2026.2.3–2026.4.2 kayıtları; EA/Stable ayrımı metinde; DAST 2026.3.1 Stable  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Kurulum Güncelleme Keşfi ve Etkin Ayar Geçişini Kanıtlamak

## Hedef ve önceki ders

[Sürüm Kanalı Paket Runtimeı ve Yapılandırma Davranışını Ayırmak](ps-rv01.md) paket runtimeı ile extension hedefini ayırır. Burada sonraki soru şudur: yeni paket bulundu mu, indirilebilir mi, kuruldu mu ve etkin işlem gerçekten onu mu kullanıyor? Tarihli release kaydı bu aşamalardan birini açıklayabilir; hepsini aynı anda doğrulamaz. Hiçbir paket indirilmedi veya çalıştırılmadı.

## Hazırlık duyurusu geçişin tamamı değildir

[Desktop 2026.3.3](https://portswigger.net/burp/releases/professional-community-2026-3-3) 21 Nisan Stable gövdesi birleşik installer için hazırlık iyileştirmesini bildirir. [2026.4](https://portswigger.net/burp/releases/professional-community-2026-4) 23 Nisan Early Adopter ve [2026.4.2](https://portswigger.net/burp/releases/professional-community-2026-4-2) 8 Mayıs Stable gövdeleri Professional/Community ortak installerını duyurur; yapılandırma ve lisans akışının devamını söyler. Ortak paket dosyası, editionların özellik veya lisans bakımından birleştiği anlamına gelmez.

Özgün dağıtım modelinde artifact A, kurulum kaydı K ve kullanıcının entitlementı E olsun. A'nın iki edition için ortaklaşması E değerini değiştirmez. K'nin eski ayarları koruması da her extensionın her yeni APIyle uyumlu olduğunun otomatik testi değildir. Bu üç alanı ayırmak, tek download düğmesinden yanlış ürün yeteneği sonucu çıkarmayı önler.

## Metinde eksilme teknik geri alma kanıtı değildir

2026.4 Early Adopter gövdesi Java binarynin kaldırıldığını ayrıca söyler. Bu cümle 2026.4.2 Stable gövdesinde yoktur. Yalnız metin farkından Java runtimeının bütünüyle kaldırıldığı veya binarynin Stableda geri getirildiği sonucu çıkarılmaz. Sürüm özeti paket içeriğinin dosya envanteri değildir.

Özgün karşılaştırma çizelgesinde üç durum vardır: A kaynağında açık beyan, B kaynağında bu konuya değinmeme, yerel paket incelemesi yapılmadı. Üçüncü durum boşken birinci ve ikinci satırdan kesin migration yönergesi üretmeyiz. Bu ders Java binary konumunu, geri dönüş yöntemini veya destek e-postasına gönderilecek mesajı üretmedi. [Montoya başlangıcı Java hedefi ve extension yaşam döngüsü](../genisletme/ps-e03.md) derleme bağımlılığı ile host runtimeını ayrı doğrular.

## Güncelleme kontrolü ile etkin motor ayrı aşamalar

[DAST 2026.3.1](https://portswigger.net/burp/releases/dast-2026-3-1) 9 Nisan Stable gövdesi update kontrolünün daha yeni scanner buildlerini görememesi sorununu düzeltir. Bu, yalnız yeni build keşfiyle ilgili beyanı taşır. Kullanıcının scannerının güncellendiği veya belirli buildin etkinleştiği anlamına gelmez.

Özgün durum zinciri:

```text
Yayımlandı → keşfedildi → seçildi → edinildi → kuruldu → etkinleşti
```

Bu bir DAST iç implementasyon diyagramı değil, her aşamanın farklı kanıt istediğini anlatan modeldir. Keşif hatası ilk iki adım arasındaki gözlemi etkileyebilir. “Güncelleme bulunamadı” sonucu yeni paket olmadığı anlamına gelmeyebilir; “bulundu” sonucu da etkinleşti anlamına gelmez. Son raporda sürüm alanının nereden geldiği yazılır: web duyurusu, yerel dosya veya çalışan işlem ölçümü. Bu görevde yalnız ilk tür vardır.

## Aynı browser numarası aynı Desktop paketi değildir

[2026.3.1 Early Adopter](https://portswigger.net/burp/releases/professional-community-2026-3-1) ve [2026.2.4 Stable](https://portswigger.net/burp/releases/professional-community-2026-2-4) 25 Martta bir dakika arayla aynı Chromium değerlerini bildirir: Windows/Mac için 146.0.7680.154, Linux için 146.0.7680.153. Yalnız bu ortak alan paketlerin bütün içeriğini eşitlemez. Chromium kaynaklarının ayrıntıları bu partide okunmadı.

Özgün sürüm tablosunda Desktop D1/D2, kanal C1/C2 ve browser B ortak olsun. B eşitliği yalnız browser sütununu eşitler. Diğer paket bileşenleri, feature flags ve kurulu yapılandırma hakkında bu kısa gövdeler veri sağlamaz. Bir eksik alanı son görülen başka sürümün değerleriyle doldurmak yanlış karşılaştırma oluşturur.

## Aday ayar hemen etkin ayar olmayabilir

[2026.2.3 Stable](https://portswigger.net/burp/releases/professional-community-edition-2026-2-3) SOCKS ayarı değişikliklerinin düzenleme sırasında değil OK ile uygulanmasını bildirir. Bu davranış, taslak ve etkin yapılandırmanın zamansal sınırını görünür kılar. [Proxy İstisnası Auth Katmanı ve Sertifika Geçişini Sürümlerle Ayırmak](ps-rv05.md) bağlantı ayağı ayrımını anlatır; burada yeni nokta ayarın ne zaman yürürlüğe girdiğidir.

Özgün modelde etkin rota R0, editördeki aday R1 olsun. Kullanıcı form alanını değiştirdi diye gözlenen sonraki bağlantının R1e ait olduğunu yazamayız; uygulama anı ayrıca gerekir. Kaynak mevcut açık bağlantıların nasıl ele alındığını, Cancel veya başka bütün ayarların davranışını bu cümlede açıklamaz. Onlar ayrı belirsizliktir. Bu görev form açmadı veya proxy rotasını değiştirmedi.

## Platform düzeltmesini başka ortama genelleme

[2026.4.1 Early Adopter](https://portswigger.net/burp/releases/professional-community-2026-4-1) 29 Nisan gövdesi macOS kullanıcılarının Bambda çalıştıramaması sorununu düzeltir. İşletim sistemi, ürün buildi, API bağımlılığı ve scriptin kendi doğruluğu farklı sütunlardır. Bu özel hata duyurusu Linux/Windows sonuçlarını veya her macOS Bambda hatasını açıklamaz. [Pasif Metin Atölyesi Montoya Extension Uygulaması](../uygulamalar/ps-ap07.md) yerel Java kanıtı bu ürün çalışma kontrolünün yerine geçmez.

## Alıştırmalar

> **Question:** 1. Installer ortaklaştı; Community kullanıcı bütün Professional özelliklerini aldı mı?
> Hayır. Paket teslimi ve entitlement ayrı sözleşmelerdir. Kaynak lisans akışının sürdüğünü söyler.

> **Question:** 2. Update ekranı yeni build buldu; etkin motor değişti mi?
> Bu gözlem keşif aşamasına aittir. Kurulum ve etkin işlem kanıtı ayrı gerekir; bu çalışmada bulunmuyor.

> **Question:** 3. EAda Java binary cümlesi var, Stableda yok. Geri getirildi diyebilir miyiz?
> Hayır. Sessizlik olumlu geri alma beyanı değildir. Paket içeriği bilinmiyor kaydı korunur.

## Okuma ve doğrulama sınırı

30 Ekim 2026 tarihinde belirtilen resmî release gövdeleri okundu. Kaynağın yayımlanma tarihi ile bu okuma tarihi farklıdır. Bağlı paket, browser notu, API veya kurulum rehberi bu partide okunmuş/çalıştırılmış sayılmadı. Özgün senaryolar açıklama amaçlıdır; runtime deneyi, Burp kurulumu, extension yükleme, tarama veya gerçek login yok. Kullanıcının kurulu sürümü, editionı, lisansı ve hesap durumu bilinmiyor. Anonim indirme ekranının lisans mesajı kullanıcı durumuna aktarılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-4-2)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-4-1)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-4)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-3-3)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-3-1)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-3-1)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-2-4)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-edition-2026-2-3)
