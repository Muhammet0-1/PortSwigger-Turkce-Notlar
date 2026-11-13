---
id: ps-b77
title: Kettled HTTP2 isteğinde temsil kaybı ve araç aktarımını izlemek
tur: ders
seviye: orta
on_kosullar:
- B76
- B57
- E08
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/http2
- https://portswigger.net/burp/documentation/desktop/http2/performing-http2-exclusive-attacks
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge 2026-10-30; API referansı 2026.7; kurulu Burp doğrulanmadı
edition: Professional ve Community; araç destek sınırı 2026-10-30 doküman gözlemi
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B76](ps-b76.md), [B57](ps-b57.md), [E08](../genisletme/ps-e08.md)

**Seviye:** orta  
**Edition:** Professional ve Community; araç destek sınırı 2026-10-30 doküman gözlemi  
**Ürün sürümü:** Belge 2026-10-30; API referansı 2026.7; kurulu Burp doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Kettled HTTP2 isteğinde temsil kaybı ve araç aktarımını izlemek

## Hedef ve ön koşul

[B76 - HTTP2 editör normalleştirmesi Inspector ve protokol kanıtı](ps-b76.md), [B57 - Intruder şablonunda hedefi ve payload konumunu ayrı modellemek](ps-b57.md) ve [E08 - Derleme fake test ve Burp çalışma doğrulamasını ayırmak](../genisletme/ps-e08.md) sonrasında bir isteğin başka araca gönderilmesinin neden aynı deney koşulunu korumayabileceğini açıkla. Kettled, Burp'un HTTP/1 benzeri metinle kayıpsız gösteremediği HTTP/2 istekleri için kullandığı terimdir. Kendi başına bir zafiyet veya sunucu sonucu adı değildir. Professional ve Community kaynakları kullanıldı; bütün dönüşüm örnekleri açıklama amaçlıdır.

## Gösterim kaybını gönderim sonucundan ayır

Kettled istekte editör header eşdeğeri yerine bildirim gösterir; body görülebilir, header düzenlemesi Inspector'da sürer. Bazı özel alan değişiklikleri bu durumu oluşturur. [Kettled kavramı](https://portswigger.net/burp/documentation/desktop/http2#kettled-requests). Inspector'ın alanları HTTP/1 satır sözdiziminden bağımsız tutması farklı değerleri temsil etmeyi mümkün kılar. [Temsil ilişkisi](https://portswigger.net/burp/documentation/desktop/http2/performing-http2-exclusive-attacks).

Özgün kâğıt modelimiz iki parçadan oluşsun: alan listesi ve body. Bir alanın kayıpsız metin gösterimi üretilemiyorsa body'nin hâlâ görünmesi bütün isteğin eksiksiz kopyalandığı anlamına gelmez. Tersine, editördeki uyarı sunucunun isteği reddettiğini göstermez; henüz sunucuya ilişkin gözlem yoktur. “Bu görünümde temsil edilemiyor” ile “protokolce geçersiz” de farklı değerlendirmelerdir. B76 normatif sınırı ayrıca kurar.

## Normalleştirme geri alma işlemi değildir

Kaynak geri almak için undo, Inspector'da ilgili değişikliği tersine çevirme veya uyarıyla HTTP/1'e düşürmeyi ayırır; son seçenek uyumsuz ayrıntıları kaybeder. [Unkettling](https://portswigger.net/burp/documentation/desktop/http2#unkettling-a-request).

Kendi soyut modelimizde N dönüşümü iki farklı ayrıntılı A ve B kaydını aynı sade C'ye çevirsin. C'den yola çıkarak önceki girdinin A mı B mi olduğunu bulamayız. Bu çoktan teke dönüşüm, bir kayıp biçimidir. Undo ise işlem geçmişi korunmuşsa önceki duruma dönmeyi hedefler; onu kayıplı sadeleştirmeyle eşitlemek yanlış olur. Model Burp'un iç algoritmasını uygulamaz; neden kaynak kaydı saklamak gerektiğini açıklar.

Bir öğrenci uyumluluk uyarısını kapattıktan sonra yeniden H2 seçip “eski isteğim geri geldi” diyebilir. Ancak protokol adını geri çevirmek atılmış ayrıntıyı kendiliğinden geri kurmaz. Eğitim defterinde dönüşüm öncesi temsil ve dönüşüm sonrası temsil ayrı sürümler olarak tutulur. Aynı dosya adını veya Repeater sekmesini kullanmak veri eşitliği sağlamaz.

## Araçlar arası aktarım deney değişkenidir

30 Ekim kaynak görünümünde Proxy, Repeater, Logger ve Scanner kettled istekleri destekler; Intruder'a aktarım normalleştirir. [Araç desteği](https://portswigger.net/burp/documentation/desktop/http2#kettled-requests). Bu bilgi kurulu ürün üzerinde denenmedi; gelecekteki sürümlere değişmez bir kural olarak taşınmamalıdır.

Kendi düşünce deneyimizde A isteği Repeater'da farklı, aktarılan C isteği Intruder'da normal sonuç versin. “Intruder aynı testi yapıp sorunu çürüttü” sonucuna varamayız; önce iki aracın sınadığı koşulların aynı olup olmadığı araştırılır. Burada payload listesi veya daha çok deneme eklemek kaybolan değişkeni geri getirmez. Önce temsil eşdeğerliği, sonra davranış karşılaştırması değerlendirilir.

Bu, bir aracı daha güvenilir ilan etmek değildir. Her aracın hangi veri modeliyle çalıştığı ve aktarımdaki değişiklik bilinirse uygun görev seçilir. Negatif bir sonuç, yalnız gerçekten kullanılan girdi ve bağlam için anlam taşır. Bir aracın iş akışına uyum sağlamak için yapılan sadeleştirme kayda açıkça eklenmelidir.

## Extension arayüzü için sadakat ayrı doğrulanır

HTTP/2 sayfası extension'ların yeni kettled istek oluşturmasıyla Burp'un ürettiği isteği değiştirmesini ayırır; ikincisi için normalleştirilmiş temsil sınırı bildirir. [Belgedeki extension sınırı](https://portswigger.net/burp/documentation/desktop/http2#kettled-requests-and-extensions). Bu genel sayfadaki sınırlama 30 Ekim belgesine aittir; bütün Montoya sürümleri ve API yolları bağımsız test edilmiş değildir.

AP07/AP08'in Java derlemesi ve fake testleri kendi sözleşmelerini sınar. O başarıyı HTTP/2 wire sadakati sertifikası gibi kullanmayız. Özgün bir adapter incelemesinde önce aldığı nesnenin hangi görünümü temsil ettiği, sonra neyi yeniden oluşturduğu sorulur. Parser'ın başarılı dönmesi, başlangıçtaki bütün özelliklerin taşındığını kanıtlamaz. Görmediği ayrıntıyı sonradan doğrulayamaz.

## Kanıt defteri kaybı görünür kılmalı

Bu ders için hazırlanan açıklama defteri; başlangıç aracı, seçili protokol, header görünümü, dönüşüm işlemi, uyarı ve sonuç temsilini ayrı alanlarda tutar. Hassas gerçek trafik yerine sentetik adlar kullanılır. Başlangıç A korunmuşken C üzerinde çalışmak, ileride karşılaştırmayı mümkün kılar. Kayıt yalnız C'yi içeriyorsa sonuç “C ile gözlendi” diye yazılır; kayıp A hakkında geniş iddia kurulmaz.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Kettled uyarısı çıktı. Zafiyet bulundu mu? Hayır; uyarı bir temsil özelliğini bildirir, sunucu davranışı veya etki kanıtı değildir.
2. N(A)=C ve N(B)=C. C'yi tekrar başka biçime çevirmek A'yı kesin verir mi? Vermez; iki olası kaynak ayrıntısı aynı sonuca indirgenmiştir. Kaynak temsil veya güvenilir işlem geçmişi gerekir.
3. Repeater→Intruder aktarımı sonrası negatif sonuç için kayıt cümlesi yaz. “Aktarımın normalleştirdiği C temsiliyle bu sonuç gözlendi; başlangıç A için eşdeğerlik kurulmadı.” Böylece deneyin gerçekten taşıdığı kanıt sınırı korunur.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde resmî Burp gövdeleri okundu. JavaDoc/RFC kullanılmışsa yalnız belirtilen API/standart bölümleri incelendi. Örnekler özgün, açıklama amaçlı modellerdir; Burp, WebSocket bağlantısı, HTTP/2 isteği veya Java Bambda çalıştırılmadı. Kurulu ürün sürümü, lisans ve kullanıcı ilerlemesi bilinmiyor.

- [Working with HTTP/2 in Burp Suite](https://portswigger.net/burp/documentation/desktop/http2)
- [Performing HTTP/2-exclusive attacks](https://portswigger.net/burp/documentation/desktop/http2/performing-http2-exclusive-attacks)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/http2)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/http2/performing-http2-exclusive-attacks)
