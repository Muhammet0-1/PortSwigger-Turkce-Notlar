---
id: ps-rv08
title: Bayt Ayar ve Duyuru Sınırında Sürüm Kanıtını Korumak
tur: ders
seviye: orta
on_kosullar:
- B33
- B50
- B16
- RV01
kaynaklar:
- https://portswigger.net/burp/releases/dast-2026-8-1
- https://portswigger.net/burp/releases/dast-2026-8
- https://portswigger.net/burp/releases/dast-2026-6
- https://portswigger.net/burp/releases/professional-community-2026-6
- https://portswigger.net/burp/releases/professional-community-2026-4-3
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Desktop 2026.4.3/2026.6; DAST 2026.6/2026.8/2026.8.1 — Stable
edition: Desktop ve DAST; her değişim ilgili ürün ve sürümle sınırlandırılmıştır
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B33](../burp/ps-b33.md), [B50](../burp/ps-b50.md), [B16](../burp/ps-b16.md), [RV01](ps-rv01.md)

**Seviye:** orta  
**Edition:** Desktop ve DAST; her değişim ilgili ürün ve sürümle sınırlandırılmıştır  
**Ürün sürümü:** Desktop 2026.4.3/2026.6; DAST 2026.6/2026.8/2026.8.1 — Stable  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Bayt Ayar ve Duyuru Sınırında Sürüm Kanıtını Korumak

## Hedef ve önceki dersler

Küçük görünen bir araç düzeltmesi, kanıtın temsilini veya testin etkin ayarını değiştirebilir. [Decoder ile katman sırasını ve özgün baytları korumak](../burp/ps-b33.md) dönüşüm sırasını, [DAST site ağacında ayar mirası ve etkin yapılandırma](../burp/ps-b50.md) etkin yapılandırmayı açıklar. Bu ders [Desktop 2026.6](https://portswigger.net/burp/releases/professional-community-2026-6) ve [2026.4.3](https://portswigger.net/burp/releases/professional-community-2026-4-3) gibi tarihli kayıtlarla korunması gereken nesneyi somutlaştırır. Önceki [Sürüm Kanalı Paket Runtimeı ve Yapılandırma Davranışını Ayırmak](ps-rv01.md) paket runtimeı modelini tekrar etmez.

## CRLF korunması görünür metinden farklı bir ölçüdür

Desktop 2026.6 Stable, 11 Haziran kaydı Decoder'a Ctrl+V ile yapıştırırken CRLF sonlarının korunmaması sorununu düzeltir. Kullanıcının gördüğü satır kırılması değişmese de girdi baytları farklılaşabilir.

Özgün zararsız örnekte iki harfin arasındaki ayırıcıyı düşün:

| Temsil | Baytlar, hexadecimal | Uzunluk |
|---|---|---|
| A, CRLF, B | `41 0D 0A 42` | 4 |
| A, LF, B | `41 0A 42` | 3 |

Bu tablo ağ mesajı veya exploit değildir; yalnız dört ve üç baytlık iki yerel kavramı gösterir. Görsel benzerlik ham eşitlik kontrolünün yerine geçmez. Önce/sonra kayıt yaparken ham kaynak, uygulanan işlem ve elde edilen bayt dizisi ayrılır. Hata düzeltilmiş olsa da eski nottaki kayıp CR baytı geri oluşmaz. Güncel kurulumda bu davranışın çalıştığı burada denenmedi.

## Kural üretiminde literal ile desen ayrılır

Aynı release URLden oluşturulan scope regexlerinde metakarakterlerin doğru escape edilmesini düzeltir. Buradaki korunacak nesne, kaynak URLnin literal sınırıdır. Özgün örnekte `kitap.example` adıyla aynı görünen desen yazıldığını düşün: yaygın regex anlamında çıplak nokta tek bir başka karakteri de karşılayabilir. `kitapXexample` negatif örneği bu farkı görünür kılar; bu bir gerçek hedef adı veya aktif kapsam denemesi değildir.

Bir exporttaki kural metninin bulunması doğru eşleşme dilinin korunduğunu göstermeyebilir. İyi bir masa başı karşılaştırma beklenen literal ad, yakın fakat yanlış ad ve kuralın hangi sözdiziminde yorumlandığını birlikte yazar. Bu ders ürünün bütün regex motoru seçeneklerini uygulamaz; DAST'ın başka sürümlerde geçerli Java regex kabulünü düzeltmesi de URLden doğru desen üretmekle aynı sorun değildir.

## Devre dışı ayar ve kullanılan ayar ayrı kanıt ister

Desktop 2026.4.3 Stable, 13 Mayıs kaydı disabled custom scan checklerin live task ve audit-only scanlerde yine çalıştırılmasını düzelttiğini söyler. Desktop 2026.6 Collaborator ayarlarının user/project kapsamına uymamasını ve common-endpoint kontrollerinde custom header uygulanmasını da düzeltir. Bu örnekler bir ayarın kaydedilmiş olmasının etkin davranışla aynı iddia olmadığını gösterir.

Özgün üç aşamalı model `tercih kaydedildi`→`işin etkin ayarı hesaplandı`→`eylem kuyruğu oluştu` şeklindedir. Bir kontrol disabled ise yalnız kutucuğun görünümü yeterli değildir; o işte çalıştırılan kontrol listesi de aynı sınıra uymalıdır. Bu taslak ürünün dahili scheduler implementasyonu değildir. İnsanların ayar kaydıyla eylem kanıtını neden ayrı tuttuğunu açıklar.

Karşı örnekte A projesinin ayarı B projesine taşınmış olsun. Aynı araç penceresi ve aynı kullanıcı, proje kapsamının da aynı olduğunu göstermez. Pozitif ve olumsuz kontrolün amacı iki projeyi karıştırmadığını göstermek olmalıdır; sır veya gerçek token bu örnekte yoktur. Bu görev herhangi bir custom check çalıştırmadı veya eski hatayı yeniden üretmedi.

## Sertifika süresi tarihli bir ürün beyanıdır

2026.6, üretilen host sertifikalarının ömrünü 199 günle sınırladığını bildirir. Bunu bütün sertifika türleri veya gelecekteki browser kuralları için evrensel sayı yapma. Bu kaynak bir Burp sürüm davranışını açıklar; güncel CA politikasını bağımsız doğrulayan standart yerine konmaz. [TLS sertifika rollerini ve güven deposunu ayırmak](../burp/ps-b16.md) browser CA, upstream ve client rollerini ayırır.

Özgün durum kaydında `üretilen host sertifikası`, `kaynak sürüm`, `bildirilen sınır`, `yerelde ölçülmedi` alanları vardır. Aynı notta root CA veya client sertifikasına aynı süre yazılmaz. Türü bilinmeyen bir sertifika hatasını bu sayıya bağlamak eksik teşhis olur.

## Ayrıntısız duyuruya ayrıntı ekleme

[DAST 2026.8.1](https://portswigger.net/burp/releases/dast-2026-8-1) 13 Ağustos Stable gövdesi yalnız performans/logging iyileşmesi der; hangi sayacın ne kadar değiştiği açıklanmaz. Bu kaynak okundu, fakat ölçülemeyen bir kazanç veya teknik kök neden öğretilmiş sayılmadı.

[DAST 2026.8](https://portswigger.net/burp/releases/dast-2026-8) CVE-2026-90481 için kritik düzeltme ve yükseltme önerisi verir; [DAST 2026.6](https://portswigger.net/burp/releases/dast-2026-6) üçüncü taraf bileşenlere ilişkin kritik düzeltmeleri genel anlatır. Desktop 2026.4.3 Windows browser crawl bağlamında yüksek etkili bir düzeltme bildirir. Bu kısa kayıtlar tam etki, affected-version aralığı, CVSS veya yeniden üretim adımlarını sağlamaz. Burada bu ayrıntılar uydurulmadı ve paket yükseltilmedi.

Özgün takip modeli üç durum taşır: üretici duyurusu mevcut, yerel etkilenen bileşen bilgisi bilinmiyor, yerel doğrulama yapılmadı. Bir CVE kimliğini okumak kullanıcının kesin etkilendiği anlamına gelmez. Aynı şekilde ayrıntı yokluğu düzeltmenin önemsizliğinin kanıtı değildir. Release özetiyle kesin olay raporu arasındaki boşluk görünür kalır.

## Alıştırmalar

> **Question:** 1. Ekranda iki satır aynı; CRLF korunmuş mu?
> Görsel karşılaştırma yetmez. Yukarıdaki iki dizinin uzunluğu 4 ve 3tür; ham bayt dizisi ayrımı gerekir.

> **Question:** 2. Custom check disabled kutusu var; eski sürümde çalışmadığı kesin mi?
> Hayır. Kaynak belirli iki iş türünde ayarın uygulanmadığını bildirir. Kayıtlı tercih ve o işin eylem kanıtı ayrı değerlendirilir.

> **Question:** 3. “Logging iyileşti” ifadesinden yüzde 20 daha az disk sonucu çıkar mı?
> Hayır. Ölçüt ve miktar yok. Kaynağı genel duyuru olarak kaydet; ölçülmemiş sonucu yazma.

## Kaynak ve doğrulama sınırı

30 Ekim 2026 tarihinde belirtilen kamu sürüm gövdeleri gerçekten okundu. Bağlı ürün belgeleri, Chromium notları, paketler ve kurulum dosyaları bu partide okunmuş/kurulmuş sayılmadı. Örnekler özgün masa başı modelleridir; ürün çıktısı veya çalıştırılmış regresyon testi değildir. Burp/DAST açılmadı, tarama veya login yapılmadı, yapılandırma değiştirilmedi. Kullanıcının kurulu sürümü, lisansı, hesabı ve öğrenme durumu bilinmiyor. Sayfanın anonim indirme arayüzü bu durumların kanıtı değildir.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-8-1)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-8)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-6)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-6)
- [portswigger.net](https://portswigger.net/burp/releases/professional-community-2026-4-3)
