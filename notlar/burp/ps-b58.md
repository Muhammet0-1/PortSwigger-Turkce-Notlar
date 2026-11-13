---
id: ps-b58
title: Intruder attack type seçimini kombinasyon hesabıyla açıklamak
tur: ders
seviye: orta
on_kosullar:
- B57
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/attack-types
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community; belirtilen kayıt ve liste özellikleri Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B57](ps-b57.md)

**Seviye:** orta  
**Edition:** Professional ve Community; belirtilen kayıt ve liste özellikleri Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Intruder attack type seçimini kombinasyon hesabıyla açıklamak

## Hedef ve ön koşul

[B57 - Intruder şablonunda hedefi ve payload konumunu ayrı modellemek](ps-b57.md) sonrasında dört attack type'ın aynı listeyi neden farklı deneylere dönüştürdüğünü elle hesapla. Buradaki ürün terimi bir istek üretme stratejisidir; herhangi bir dış hedef için yetki anlamına gelmez. İki edition'ın belgelerinde ortak açıklanan mekanizmayı, yalnız renk ve boy değerlerinden oluşan sentetik veriyle inceliyoruz.

## Dört tür dört eşleme kuralıdır

Sniper, tek listeyi konumlara sırayla uygular; Battering ram her adımda aynı değeri bütün konumlara yerleştirir. Pitchfork konum başına listeleri sıra numarasıyla eşler ve en kısa listeyle biter. Cluster bomb listelerin Kartezyen çarpımını üretir. [Türlerin tanımı](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/attack-types).

Kendi örneğimizde temel renk `gri`, temel boy `orta`; iki konum ve `mavi,sari` listesi olsun. Sniper'ın dört mantıksal denemesi `(mavi,orta)`, `(sari,orta)`, `(gri,mavi)`, `(gri,sari)` olur. Burada boy alanına renk sözcükleri göndermek özellikle modelin alan türünü bilmediğini gösterir. Battering ram ise `(mavi,mavi)`, `(sari,sari)` üretir. Bu değerler anlamsız olabilir; otomasyon veri sözleşmesini kendiliğinden anlamaz.

## Eşli liste ile bütün çiftler aynı araştırma değildir

Alanlara uygun ayrı listeler tanımlayalım: renkler `mavi,sari`, boylar `kucuk,orta,buyuk`. Pitchfork iki çift üretir: `(mavi,kucuk)`, `(sari,orta)`. Üçüncü boy başka bir renk değeri olmadığı için kullanılmaz. Cluster bomb altı çift üretir; her renk üç boyla eşleşir. Sonuç sayısı daha büyük olsa da iki yöntemin yanıtladığı soru farklıdır.

Özgün bir stok kataloğunda satırlar belirli renk-boy ürün çiftlerini temsil ediyorsa Pitchfork bu ilişkileri korumak için kullanılabilir; listelerin sıraları da veri sözleşmesinin parçasıdır. Sadece bir listenin alfabetik sıralanması çiftleri bozabilir. Bütün olası renk-boy bileşimlerini araştırmak istiyorsak çarpım modeli uygundur. Ancak gerçek uygulamanın desteklemediği çiftlerin reddedilmesi güvenlik kusuru değildir.

## Sayı hesabı varsayımlarıyla birlikte yazılır

p konum ve n elemanlı tek liste için Sniper p×n, Battering ram n temel varyant üretir. Ayrı listelerde Pitchfork en küçük uzunluk, Cluster bomb uzunlukların çarpımı kadar varyant üretir. Bu hesaplar payload işleme kurallarıyla eleme yapılmadığını, listelerin tanımlı olduğunu ve temel üretim modelini anlatır. Baseline, yeniden deneme ve yönlendirmeler toplam ağ isteğine ayrıca katkı yapabilir.

Kendi bütçe örneğimizde üç listenin uzunluğu 4, 5 ve 6 olsun. Çarpım 120'dir. Dördüncü 7 elemanlı liste eklendiğinde toplam 127 değil 840 olur; büyüme toplamsal değildir. Tek bir alanın seçeneklerini ikiye katlamak diğerleri sabitken çarpımı ikiye katlar. Buna karşılık Pitchfork'ta yalnız en uzun listeyi uzatmak en kısa liste değişmedikçe deneme sayısını artırmaz.

## Kapsam sayıyla aynı şey değildir

“Altı deneme tamamlandı” demek altı farklı hipotezin iyi sınandığı anlamına gelmez. Aynı değerin listede tekrarı veya iki farklı ham değerin aynı normalize sonuca dönüşmesi deney çeşitliliğini azaltır. Sonuçlara bakmadan önce mantıksal çiftleri, işlenmiş değerleri ve beklenen değişkeni yazmak bu tekrarları ortaya çıkarır. Yerel aritmetik Burp'un gerçek istek sırasını, eşzamanlılığını veya sunucu davranışını doğrulamaz.

Bu dersin devamında [B26 - Audit bütçesini hız doğruluk ve atlanan kapsamla okumak](ps-b26.md) kaynak bütçesinin genel mantığını verir. Buradaki ayrı kazanım, isteklerin sayısından önce eşleme kuralının neyi koruduğunu ve neyi çaprazladığını görebilmektir. Tek bir alanla başlanması kimi araştırmada daha açıklanabilir sonuç verir; daha büyük çarpım kendiliğinden daha iyi kanıt değildir.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Üç konum, dört değer için Sniper ve Battering ram sayıları nedir? 12 ve 4 temel varyant; ek trafik bu sayılara dahil değildir.
2. Uzunluklar 3, 5, 2. Pitchfork ve Cluster bomb? 2 ve 30. Biri satır eşlemesi, diğeri tüm kombinasyonları üretir.
3. İki renk ve üç boy için altı çifti yaz; sonra yalnız `(mavi,kucuk)` ve `(sari,buyuk)` ilişkisini koruyan listeler tasarla. Çarpım tüm altı çifti kapsar; eşli listeler `mavi,sari` ile `kucuk,buyuk` olur. Orta boyu eklemek iki bağımsız listenin satır ilişkisini değiştirebilir.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Burp Intruder attack types](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/attack-types)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/attack-types)
