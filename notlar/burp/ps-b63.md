---
id: ps-b63
title: Intruder sonuçlarında sınıflandırma çıkarma ve kanıtı ayırmak
tur: ders
seviye: orta
on_kosullar:
- B62
- B34
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/intruder/uses
- https://portswigger.net/burp/documentation/desktop/tools/intruder/uses/enumerating
- https://portswigger.net/burp/documentation/desktop/tools/intruder/uses/fuzzing
- https://portswigger.net/burp/documentation/desktop/tools/intruder/uses/harvesting
- https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/settings
- https://portswigger.net/burp/documentation/desktop/tools/intruder/results
- https://portswigger.net/burp/documentation/desktop/tools/intruder/results/viewing-results
- https://portswigger.net/burp/documentation/desktop/tools/intruder/results/analyzing-results
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community; belirtilen kayıt ve liste özellikleri Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B62](ps-b62.md), [B34](ps-b34.md)

**Seviye:** orta  
**Edition:** Professional ve Community; belirtilen kayıt ve liste özellikleri Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Intruder sonuçlarında sınıflandırma çıkarma ve kanıtı ayırmak

## Hedef ve ön koşul

[B62 - Intruder havuzunda ortak kapasiteyi ve gerçek istek bütçesini ayırmak](ps-b62.md) ve [B34 - Comparer ile gözlenen farkı nedensel farktan ayırmak](ps-b34.md) sonrasında bir sonuç sütununun hangi soruya yanıt verdiğini açıkla. Amaç çok sayıda satırdan dikkat gerektirenleri ayırırken otomasyon sinyalini doğrulanmış zafiyet saymamaktır. Buradaki katalog örnekleri özgün sentetik veri tasarımlarıdır; gerçek kullanıcı veya gizli veri çıkarımı yapılmadı. İki edition sonuç görünümünü sunar; sütun kopyalama gibi Professional etiketli işlemler ayrı değerlendirilir.

## Üç kullanımın çıktısı farklıdır

Resmî kullanım ailesi enumeration, fuzzing ve harvesting'i ayırır: olası kimliklerin yanıtlarını sınıflandırmak, değişik girdilerin hata davranışını incelemek ve yanıttan seçili veri çıkarmak. [Kullanım aileleri](https://portswigger.net/burp/documentation/desktop/tools/intruder/uses). Kendi katalog modelimizde bunlar sırasıyla “kart var mı”, “renk biçimi nasıl reddediliyor” ve “kart başlığı ne” sorularıdır. Aynı endpoint ve benzer istekler kullanılsa bile başarı ölçütleri birbirinin yerine geçmez.

Özgün üç fixture şöyle tasarlanır: bulunmayan kart için `200 / Kayıt yok`, bulunan kart için `200 / Mavi kart`, oturum hatası için `200 / Yeniden giriş`. Üçü de 200 döndürür; durum kodu tek başına geçerli kimliği ayırmaz. İçerik farkı bir sınıflandırıcı tasarlamaya yardım eder; başka hesaba ait yetkisiz erişim veya güvenlik etkisi bu fixture'dan çıkmaz.

## Match, extract ve yansıma ayrı ölçümlerdir

Grep-match seçili ifadenin eşleşme sayısını, grep-extract seçili veriyi, grep-payload ise payload'ın yanıtta görülmesini izler. Extract bir yanıtta birden çok eşleşmeyi ayrı satırlarda gösterebilir. [Grep ayarları](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/settings#grep-match). Bu sütunların hepsini “başarılı istek” olarak okumak ölçümün anlamını kaybettirir.

Kendi katalog sayfamızda `Kart` sözcüğü hem menüde hem içerikte geçsin. İki eşleşme iki kart döndüğü anlamına gelmez. Aynı sayfadan başlığı çıkaran kural şablon değişince menü başlığını alabilir; dolu hücre olması doğru alanın seçildiğini kanıtlamaz. Yansıtılan etiket ise sadece verinin nerede göründüğüne dair sinyaldir. HTML metninde güvenle escape edilmiş görünüm ile çalışabilir kod bağlamı farklıdır; bu ayrım [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) ile devam eder.

## Süre ve uzunluk kontrol gerektiren sinyallerdir

Sonuç tablosu istek indeksi, payload, durum, uzunluk, hata/timeout ve yanıtın başlaması/tamamlanması sürelerini ayırır. Yönlendirme varsa ara mesajlar seçili öğede incelenebilir. [Sonuç görünümü](https://portswigger.net/burp/documentation/desktop/tools/intruder/results/viewing-results). Bu alanların her biri farklı hata nedenlerini daraltabilir.

Özgün örnekte bir satır 600, diğeri 800 bayt olsun. İkinci yanıt daha uzun bir dil çevirisi, ek menü veya farklı hata şablonu içerebilir. Aynı şekilde uzun tamamlanma süresi yavaş gövde aktarımından kaynaklanırken ilk bayt gecikmesi farklı kalabilir. Tek yavaş satır zaman temelli bir güvenlik mekanizmasını kanıtlamaz. Hesap, oturum, bağlantı koşulu ve normal tekrarların oynaklığıyla karşılaştırmak gerekir.

## Sınıflandırıcıyı karşıörnekle sınamak

Enumeration belgesi sıra dışı yanıtları incelemeyi; fuzzing belgesi hata ifadeleriyle ayırmayı; harvesting belgesi çıkarılan alanı analiz etmeyi anlatır. Bu üç mekanizmayı kendi fixture'larımızda pozitif, negatif ve belirsiz sınıfa ayırırız. “Kayıt yok” ifadesi sayfanın yardım metninde de geçiyorsa yalnız kelime eşleşmesine dayanan sınıflandırıcı başarısız olur. Kontrol, bütün beklenen yanıt türlerini kapsamalıdır.

Sonuç defterinde ham öğe referansı, kullanılan sınıflandırma kuralı ve yorumu ayrı tutulur. “İlginç uzunluk farkı”, “beklenen katalog alanı bulundu” ve “yetkisiz veri erişimi doğrulandı” farklı iddialardır. Burada yalnız ilk ikisinin nasıl tasarlanacağı açıklanır; gerçek uygulama bulgusu veya canlı lab sonucu ileri sürülmez.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Grep-match 3 gösteriyor. Üç güvenlik açığı var mı? Hayır; seçili ifadenin eşleşme sayısıdır, neden ve etki ayrıca incelenir.
2. Bir yanıttan iki çıkarım satırı oluştu. İki istek gönderilmiş sayılır mı? Hayır; aynı yanıtın birden fazla alanı olabilir. İstek kimliğini koru.
3. Üç 200 yanıtını ayıran kontrol tablosu yaz. Beklenen başlık/iş alanı, oturum göstergesi ve hata mesajını ayrı sütunlarda incele; hiçbirinin güvenilir olmadığı durumda “belirsiz” bırak. Yanlış kesinliktense açık eksik ölçüm doğru sonuçtur.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Typical uses for Burp Intruder](https://portswigger.net/burp/documentation/desktop/tools/intruder/uses)
- [Enumerating identifiers](https://portswigger.net/burp/documentation/desktop/tools/intruder/uses/enumerating)
- [Fuzzing for vulnerabilities](https://portswigger.net/burp/documentation/desktop/tools/intruder/uses/fuzzing)
- [Harvesting useful data](https://portswigger.net/burp/documentation/desktop/tools/intruder/uses/harvesting)
- [Burp Intruder attack settings](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/settings)
- [Burp Intruder attack results](https://portswigger.net/burp/documentation/desktop/tools/intruder/results)
- [Viewing attack results](https://portswigger.net/burp/documentation/desktop/tools/intruder/results/viewing-results)
- [Analyzing attack results](https://portswigger.net/burp/documentation/desktop/tools/intruder/results/analyzing-results)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/uses)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/uses/enumerating)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/uses/fuzzing)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/uses/harvesting)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/settings)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/results)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/results/viewing-results)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/results/analyzing-results)
