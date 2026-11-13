---
id: ps-b57
title: Intruder şablonunda hedefi ve payload konumunu ayrı modellemek
tur: ders
seviye: orta
on_kosullar:
- PF01
- B06
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/intruder
- https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/positions
- https://portswigger.net/burp/documentation/desktop/tools/intruder/getting-started
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community; belirtilen kayıt ve liste özellikleri Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](../temeller/ps-pf01.md), [B06](ps-b06.md)

**Seviye:** orta  
**Edition:** Professional ve Community; belirtilen kayıt ve liste özellikleri Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Intruder şablonunda hedefi ve payload konumunu ayrı modellemek

## Hedef ve ön koşul

[PF01 - HTTP Mesajını Bayt ve Anlam Katmanlarında Okumak](../temeller/ps-pf01.md) ve [B06 - Repeater ile tek değişkenli istek deneyi](ps-b06.md) sonrasında bir istek şablonundan hangi baytların değişeceğini, hangilerinin sabit kalacağını hesaplayabil. Intruder iki masaüstü edition'da bulunur; bu ders ürünün hızını veya kurulu lisansını ölçmez. Örnekler bir renk kataloğunun kâğıt üstü HTTP modelleridir; hiçbir sunucuya gönderilmez. Repeater'daki tek değişken ilkesini burada çok sayıda planlı varyant için sürdürüyoruz.

## Şablon, konum ve payload üç ayrı nesnedir

Intruder aynı temel isteğin seçili alanlarını farklı değerlerle değiştirebilir. Konum, editördeki `§` işaretleriyle gösterilir; istekte yazılmış sıradan `§` karakteri kendi başına konum oluşturmaz. İşaretli metin payload ile değiştirilir. Atanmayan konum özgün metnini korurken arayüz işaretleri gönderilen mesajdan çıkar. [Konum sözleşmesi](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/positions).

Özgün şablonumuz yalnız bir parametre değerini işaretlesin:

```text
GET /katalog?renk=§mavi§&boy=orta HTTP/1.1
Host: egitim.invalid
```

Payload `sari` ise mantıksal sonuç `/katalog?renk=sari&boy=orta` olur. `mavisari` sonucu beklemek değiştirmenin ekleme sanıldığını gösterir. Boş bir konum işaretlenirse çevrede silinecek metin olmadığından ekleme benzeri davranış doğar. Aynı payload listesi farklı seçim sınırlarında farklı deneye dönüşür: bütün `renk=mavi` alanını seçmek alan adını da kaybettirir.

## Görünür seçim sınırı deney sınırıdır

Add seçili metni veya boş konumu işaretleyebilir; seçim varken Clear ve Auto yalnız seçili alana uygulanabilir. Auto ile yerleştirilen konumların temel parametre değerini değiştirecek mi, yoksa ona ekleme yapacak mı şekilde kurulacağı ayara bağlıdır. Bu yüzden elle tasarlanan hipotezden sonra Auto kullanmak, sessizce yeni değişkenler ekleyebilir. Kontrol kaydı olarak her konum için alan adı, başlangıç değeri, beklenen yeni değer ve neden seçildiği yazılır.

Özgün kontrolümüzde `boy=orta` sabit kalmalıdır. Bir önizleme satırında boyun da değişmesi, ilginç bir yanıt aramadan önce şablonun yanlış kurulduğunu gösterir. Bu denetimi sunucunun sonucu üzerinden yapmak gereksizdir: şablonun kendisi yanlışsa sonuçlar doğru hipotezi sınamaz. Başlangıç isteğinde temsilî cookie veya token bulunsa bile bu derste onları değişken listesine katmayız.

## Bağlantı hedefi ile Host aynı bilgi değildir

Hedef ayarında bağlantının nereye gideceği seçilir. Varsayılan Host güncellemesi onu hedefle eşleyebilir; bu seçenek kapalıysa ikisi ayrılabilir. [Hedef ve Host](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/positions). `egitim.invalid` burada yalnız yazılı örnektir. Bir adresi şablona yazmak o adrese test yetkisi vermez.

Masa başı hata senaryosunda analist A ortamının isteğini B ortamı için kopyalar, bağlantı hedefini değiştirir fakat eski Host'u korur. Sonra farklı yanıtı payload etkisi sanır. En az iki değişken değişmiştir: yönlendirme bağlamı ve alan değeri. Deney kaydı hedefin scheme, host ve port bileşenlerini, Host/authority bağlamını ve seçili konumu birlikte tutmalıdır. Ürün seçeneği tek başına bu tutarlılığı kanıtlamaz.

## İlk hazırlık ile ilk gözlem arasındaki sınır

Belgedeki başlangıç öğreticisi konum, tür ve listeyi ayarladıktan sonra uzunluk farkını incelemeye geçirir. Burada onun canlı lab adımlarını yürütmüyoruz. Sıra önemlidir: önce neyin üretileceği açıklanır, sonra gözlenen farkın anlamı araştırılır. Konumu anlamadan yalnız farklı uzunluğu seçmek, yanlış alanı değiştiren deneyi de başarılı gösterebilir. Scanner insertion point kavramı için [B25 - Insertion point ile doğru veri katmanını sınamak](ps-b25.md) ayrı bir mekanizmayı anlatır; iki arayüzde benzer seçim görmek aynı yürütme anlamına gelmez.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. `renk=§mavi§` konumuna boş değer yerleşirse ne kalır? `renk=`; özgün değer silinir. Boş payload değişikliği atlamak anlamına gelmez.
2. Aynı denemede Host ve renk değişti. Yanıt farkını renge bağlayabilir miyiz? Hayır; bağlantı/uygulama bağlamını sabitleyen kontrol gerekir.
3. `renk=mavi&boy=orta` için yalnız boyu değiştiren şablon ve beklenen sonuç yaz. `renk=mavi&boy=§orta§`, payload `kucuk`, sonuç `renk=mavi&boy=kucuk`. Sabit renk, hipotezin denetimidir.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Burp Intruder](https://portswigger.net/burp/documentation/desktop/tools/intruder)
- [Burp Intruder payload positions](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/positions)
- [Getting started with Burp Intruder](https://portswigger.net/burp/documentation/desktop/tools/intruder/getting-started)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/positions)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/getting-started)
