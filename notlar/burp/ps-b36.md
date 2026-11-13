---
id: ps-b36
title: Sequencer istatistiklerini tahmin edilebilirlik iddiasından ayırmak
tur: ders
seviye: orta
on_kosullar:
- B35
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/sequencer/results/tests
- https://portswigger.net/burp/documentation/desktop/tools/sequencer/results
- https://portswigger.net/burp/documentation/desktop/tools/sequencer
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community Edition
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B35](ps-b35.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Professional ve Community Edition  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Sequencer istatistiklerini tahmin edilebilirlik iddiasından ayırmak

## Hedef ve ön koşul

[B35 - Sequencer örneklemesinde token kaynağını ve dönüşümü denetlemek](ps-b35.md) sonrasında bir rastgelelik sinyalinin hangi varsayım altında anlamlı olduğunu ve hangi güvenlik sorularını yanıtlamadığını açıkla. İstatistik bir token üreticisinin kaynak kodunu veya gizli durumunu incelemez. Bu nottaki kısa diziler gerçek Sequencer sonucu üretmek için yeterli örnek değil, kavramı göstermek için tasarlanmış modellerdir.

## Eşik daha küçük olunca kanıt gereksinimi değişir

Sequencer testleri rastgele üretim varsayımıyla örneğin özelliklerini değerlendirir; significance eşiği düştükçe bu varsayımı reddetmek için daha güçlü kanıt gerekir. [Test modeli](https://portswigger.net/burp/documentation/desktop/tools/sequencer/results/tests#how-the-tests-work). Bir p-değerini “tokenın rastgele olma olasılığı” diye okumak doğru değildir; yorum, varsayılan model altında gözlenen türdeki sapmayla ilgilidir.

Özgün açıklama için aynı ölçümün p-değeri 0,02 olsun. 0,05 eşiğinde reddetme yönünde, 0,01 eşiğinde reddetmeme yönünde karar çıkar. Verinin kendisi değişmedi; karar eşiği değişti. İkinci sonucu “artık kriptografik olarak güvenli” diye sunmak mantıksal bir sıçramadır. Testin ayırt etme gücü ve örnek büyüklüğü de önemini korur.

## Dengeli görünüm sıra bağımsızlığı değildir

Şu iki küçük diziyi kâğıt üzerinde karşılaştır:

```text
A: 0 1 0 1 0 1 0 1
B: 0 0 1 0 1 1 0 1
```

Her ikisinde de dört sıfır ve dört bir vardır. Sayım tek başına A'nın düzenli dönüşümlü yapısını ayıramaz. Transition, run ve başka testler farklı yapıları araştırır; karakter/bit test aileleri tek bir frekans kontrolüne indirgenmez. İki sütun sürekli aynı biti taşıyorsa onları bağımsız bilgi gibi toplamak da yanıltır; correlation kontrolünün amacı bu tür bağımlılıkları ele almaktır. [Test aileleri](https://portswigger.net/burp/documentation/desktop/tools/sequencer/results/tests#correlation-test).

Bu sekiz değerle anlamlı bir Burp güvenlik sonucu çıkarmıyoruz. Model yalnız farklı testlerin neden var olduğunu gösterir. Aynı şekilde sıkıştırılabilen yapı bir düzen işaretidir; sıkıştırılamayan her veri saldırgana karşı sır saklıyor sonucu doğmaz.

## Effective entropy sınırlı bir ölçüdür

Sonuç ekranındaki effective entropy, seçilen eşiklerde testleri geçen bit sayısını ifade eder. Reliability örnek büyüklüğüne dayanır; küçük örnekte karakter analizi gösterilmeyebilir. [Sonuç yorumlama](https://portswigger.net/burp/documentation/desktop/tools/sequencer/results). Bu ölçü üreticinin gerçek kriptografik min-entropy değerinin veya hesap ele geçirme zorluğunun genel ispatı değildir.

Özgün karşıörnek olarak saldırganın zaten bildiği uzun bir sabit sayı listesi düşün. Listedeki değerlerin dağılımı birçok istatistikte iyi görünebilir; sıradaki değer listenin sırası biliniyorsa yine bilinir. Ters yönde, tokenın ilk karakterinin sürüm etiketi olması bir bit düzeni oluşturur; kalan gizli kısmın tahmin edilmesinin pratik olduğu sonucu kendiliğinden çıkmaz. Yapı, tahmin ve kullanım etkisi ayrı sorulardır.

## Sonuç cümlesi örnek ve kapsamı taşımalıdır

Uygun kayıt, örnek kaynağını, sıra korunmasını, filtre/padding kararlarını, sayıyı, eşikleri ve sapmanın pozisyonunu içerir. “Token güvenli” gibi sınırsız özet yerine “bu örnekte seçili testler şu pozisyonda sapma gösterdi” denir. Tokenın expiry, session bağı ve yeniden kullanım davranışı bu analizden bağımsız kontrollerdir. Kaynağın FIPS test sonucu göstermesi de tüm uygulamanın FIPS sertifikası olduğu anlamına gelmez.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. p=0,02 sonucu 0,01 eşiğinde reddedilmedi. Rastgelelik ispatlandı mı? Hayır; reddetmeme, varsayımın doğruluğunu kanıtlamaz.
2. A dizisinde sıfır/bir dengesi var. Hangi özellik hâlâ açık? Sıra bağımlılığı; her değer bir öncekinin tersidir.
3. “128 bit güvenli token” cümlesini ölçüye sadık hale getir. Örnek büyüklüğü, ayarlar ve eşik verilerek “seçili testlerden geçen bitlerin sayısı” denir; saldırgan bilgisi ve token kullanım kontrolleri ayrıca incelenir.

</details>

Mevcut bağlantı: Sequencer ve Token Rastgeleliği (bu derleme dışında)

## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Burp Sequencer randomness tests](https://portswigger.net/burp/documentation/desktop/tools/sequencer/results/tests)
- [Burp Sequencer analysis results](https://portswigger.net/burp/documentation/desktop/tools/sequencer/results)
- [Burp Sequencer](https://portswigger.net/burp/documentation/desktop/tools/sequencer)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/sequencer/results/tests)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/sequencer/results)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/sequencer)
