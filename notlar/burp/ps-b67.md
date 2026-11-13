---
id: ps-b67
title: Site map görünümünde filtre eşdeğerliğini ve script dönüşümünü denetlemek
tur: ders
seviye: orta
on_kosullar:
- B66
- E04
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/target/site-map/site-map-filter
- https://portswigger.net/burp/documentation/desktop/tools/target/site-map/scripts
- https://portswigger.net/burp/documentation/desktop/tools/target/site-map/site-map-layout
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community; açıkça belirtilen alt işlevler Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B66](ps-b66.md), [E04](../genisletme/ps-e04.md)

**Seviye:** orta  
**Edition:** Professional ve Community; açıkça belirtilen alt işlevler Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Site map görünümünde filtre eşdeğerliğini ve script dönüşümünü denetlemek

## Hedef ve ön koşul

[B66 - Site map kaydının kaynağını ve istenmişlik durumunu izlemek](ps-b66.md) ve [E04 - Bambda filtre ve kolonlarında bağlam boş değer ve maliyet](../genisletme/ps-e04.md) sonrasında ayar tabanlı görünüm filtresini script'e çevirmenin neden birebir eşdeğerlik garantisi olmadığını açıkla. Intruder'ın capture filtresinden farklı olarak bu ders site map'in görüntüleme seçimini ele alır. Genel filtre iki edition'da belgelenmiştir; yanıt metninde arama Professional işaretlidir. Burada Java script çalıştırılmadı; aşağıdaki tablo ve koşullar mantıksal modellerdir.

## Görünüm seçimi verinin kökenini değiştirmez

Site map display filter gizlenen öğeleri silmez. Scope, istenmişlik, parametre, MIME, status, uzantı ve annotation gibi ölçütler kullanılabilir; aynı veriye bağlı yeni pencerelere farklı filtreler uygulanabilir. [Filtre](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/site-map-filter) ve [pencere düzeni](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/site-map-layout).

Özgün tabloda dört satır olsun: A istenmiş 200 HTML, B istenmemiş link, C istenmiş 404 HTML, D istenmiş 200 resim. “Yalnız istenmiş ve bulunamadı olmayan öğeler” koşulu A ve D'yi bırakır. Buna HTML koşulu eklenirse yalnız A kalır. Bu temiz görünüm diğer üç satırın hiç keşfedilmediği veya scope dışı olduğu anlamına gelmez. Filtreler soruyu daraltır; tarihsel veriyi yeniden tanımlamaz.

## Script dönüşümünde desteklenmeyen koşullar kaybolabilir

Güncel belge, ayarlardan script'e dönüşümde **Show only requested items** ve **Hide not-found items** seçeneklerinin taşınmadığını belirtir. [Dönüşüm sınırı](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/scripts#converting-filter-settings-to-scripts). Dolayısıyla “dönüştür” düğmesi eksiksiz davranış koruması olarak görülmez.

Aynı fixture'da başlangıç filtresi üç koşul içersin: istenmiş, bulunamadı olmayan ve HTML. Sonuç yalnız A'dır. İlk iki koşul düşerse HTML yanıtı olan C de görünebilir. B'nin hangi bilgiyle temsil edildiğine göre davranış ayrıca incelenmelidir; istenmemiş öğeyi response varmış gibi kullanmak ayrı bir hatadır. Amaç ürün API'sinin burada uygulanmamış ayrıntısını tahmin etmek değil, dönüşüm öncesi ve sonrası beklenen üyeliği açıkça karşılaştırmaktır.

## Derlenmesi seçim mantığını kanıtlamaz

Site map script bağlamı SiteMapNode ve Utilities sunar. Script mevcut ve gelecekte eklenen öğelere uygulanır; pahalı işleme Burp'u yavaşlatabilir. [Script bağlamı](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/scripts#creating-your-script). Başka bir Bambda bağlamındaki değişkenlerin aynı olduğunu varsaymak doğru değildir.

Kendi modelimiz “POST ve annotation var” koşulunu seçsin. Parantez hatasıyla “POST veya annotation var” yazılırsa kod derlenebilir ama daha geniş küme döndürür. Bir GET öğesini sırf notu var diye göstermesi hatayı görünür kılar. İyi fixture'lar dört kombinasyonu içerir: iki koşul doğru, yalnız ilki doğru, yalnız ikincisi doğru ve ikisi de yanlış. Bu, filtre davranışını yalnız beklenen bir pozitif örnekle sınamaktan daha güçlüdür.

## Yeni pencere bağımsız snapshot değildir

Pencereler aynı temel site map verisini gösterir; yalnız seçim ve görünüm düzeni farklı olabilir. Yeni pencerede filtreyi sıfırlamak önceki dar görünümü denetlemeye yardım eder, fakat tarihsel veri kopyası üretmez. A penceresinde bir kayıt görülüp B'de görünmüyorsa önce filtre ve seçili dal karşılaştırılır; otomatik olarak veri kaybı veya farklı test koşusu sonucu çıkarılmaz.

Özgün çalışma defterinde pencere adı, seçili dal, filtre sürümü ve beklenen fixture üyeleri bulunur. Script'i kütüphanede mevcut sürümün üzerine kaydetmek ile yeni sürüm olarak kaydetmek de tekrar üretme açısından ayrılır. Bu notun koşulları açıklama amaçlıdır; Burp içinde derleme veya gerçek SiteMapNode nesnesiyle yürütme iddiası yoktur. Çalışan extension doğrulamasının sınırları [E08 - Derleme fake test ve Burp çalışma doğrulamasını ayırmak](../genisletme/ps-e08.md) içinde ayrıca anlatılır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Filtreyle gizlenen öğe silindi mi? Hayır; görünüm kuralı sıfırlanınca tekrar görünebilir. Delete işlemi ayrı davranıştır.
2. Üç koşullu filtre script'e çevrildi. İki seçeneğin desteklenmemesi ne gerektirir? Önce/sonra fixture üyeliğini karşılaştırmak; derleme başarısı eşdeğerliği kanıtlamaz.
3. POST/annotation için dört satırlı doğruluk tablosu kur. AND yalnız iki koşul da doğruyken kabul eder; OR üç satırı kabul eder. Yanlış operatörü yakalayan negatif örnekler özellikle gereklidir.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Filtering the site map](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/site-map-filter)
- [Filtering the site map with scripts](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/scripts)
- [Editing the site map layout](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/site-map-layout)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/site-map-filter)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/scripts)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/site-map-layout)
