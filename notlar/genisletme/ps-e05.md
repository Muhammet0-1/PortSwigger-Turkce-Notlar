---
id: ps-e05
title: Custom action içinde seçim dönüşüm ve editör durumunu ayırmak
tur: ders
seviye: orta
on_kosullar:
- E04
- B08
- PF02
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas/creating/writing-custom-actions/writing-guide
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; Montoya API referansı 2026.7
edition: Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [E04](ps-e04.md), [B08](../burp/ps-b08.md), [PF02](../temeller/ps-pf02.md)

**Seviye:** orta  
**Edition:** Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; Montoya API referansı 2026.7  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Custom action içinde seçim dönüşüm ve editör durumunu ayırmak

## Hedef ve ön koşul

[E04 - Bambda filtre ve kolonlarında bağlam boş değer ve maliyet](ps-e04.md) ve [B08 - Message editor ve Inspector ile temsil bayt ayrımı](../burp/ps-b08.md) sonrasında Repeater custom action'ın hangi mesaj kopyasını okuduğunu, seçimin sınırlarını ve dönüşümün yan etkisini açıklayabil. Özellik Professional'dır. Burada bir custom action import edilmedi; AP07 aynı dönüşüm fikrini ayrı, ağsız panelde sınar.

## Dört nesne dört ayrı soru

Custom action API'si mesaj, seçim, editör ve genel Montoya erişimini ayırır. Response, seçim veya HttpService bulunmayabilir; kullanım öncesi kontrol gerekir. [API access ve missing content](https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas/creating/writing-custom-actions/writing-guide#api-access). Seçim yokluğunu “bütün mesajı işle” diye otomatik yorumlamak kullanıcı niyetini genişletebilir.

Özgün örnekte request gövdesindeki bir percent-encoded alan seçilsin. Dönüşümün girdi sözleşmesi ASCII percent gösterimi, UTF-8 sonucu ve tek decode katmanıdır. Seçim yanlışlıkla header ile gövde sınırını içerirse aynı algoritma artık alan değerini değil mesajın yapısını değiştirir. Bu nedenle seçim başlangıcı ve sonu testin bir parçasıdır.

## Editör görüntüsü mevcut mesaj nesnesi değildir

`EditorPane.set()` editördeki içeriği değiştirir; aynı action içindeki başlangıç mesaj nesnesini güncellemez. Yeni değeri tekrar kullanmak için kendi değişkeninde tutmak gerekir. [Modifying editor content](https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas/creating/writing-custom-actions/writing-guide#modifying-editor-content).

Özgün durum tablosu:

| Adım | Başlangıç nesnesi | Yeni değişken | Editör |
|---|---|---|---|
| Oku | A | Yok | A |
| Dönüştür | A | B | A |
| Editöre set | A | B | B |

Son satırda başlangıç nesnesini loglamak A'yı gösterirse dönüşüm başarısız sanılabilir. Tam tersine yalnız editöre B yazılması, B'nin hedefe gönderildiğini kanıtlamaz. Görüntü, veri nesnesi ve ağ eylemi birbirinden ayrı kaydedilir.

## Encoding katmanına bir kez dokun

`%252F` bir kez decode edilince `%2F`, ikinci kez edilince `/` olur. `A+B` genel percent bağlamında artı olarak kalabilirken form bağlamında boşluk anlamına gelir. Bu AP07 tasarımının açık sözleşmesidir; her sunucunun aynı sırayı kullandığı iddia edilmez. Hatalı `%`, hatalı hex ve geçersiz UTF-8 girdileri belirsiz düzeltme yerine reddedilir.

Seçim aralıkları başlangıç dahil, bitiş hariç modelle açıklanır. Ancak API byte konumu ile Java String indeksi aynı varsayılmamalıdır; Türkçe harf ve emoji fixture'ları bunu görünür kılar. Kaynak snippet'ini körce kopyalamak yerine kullanılan veri temsilini doğrulamak gerekir. AP07 bu nedenle tam mesajı seçime göre tekrar kurmaz; yalnız kullanıcı metnini işler.

## Yan etkiyi ayrı tasarla

Kaynak custom action'ın mesaj gönderebildiğini, dosya yazabildiğini ve shell komutu çalıştırabildiğini gösterir. Shell'in tek string komut yolu kullanıcı girdisiyle tehlikelidir. [Custom actions guide](https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas/creating/writing-custom-actions/writing-guide). Bu derste bunlar yetenek sınırı olarak incelenir; uygulanmaz.

Özgün tasarım kararımız: dönüşüm çekirdeği hiçbir araç veya ağ nesnesi almasın. Kullanıcı sonucunu görür; gönderme başka, açık bir işlem olarak kalır. Hata mesajı raw token veya tüm request'i loglamaz. Böylece testler yanlış encoding'i ararken kazara hedef etkileşimi üretmez.

<details><summary>Üç alıştırma ve çözümleri</summary>

1. set(B) sonrası başlangıç nesnesi A dönüyor. Kesin API hatası mı? Hayır; belge bu nesnenin otomatik güncellenmediğini belirtir.
2. `%252F` beklenenden farklı path oldu. Muhtemel neden? Decode katmanı iki kez uygulanmış olabilir; bir kez ve iki kez sonuçları ayrı test et.
3. Boş seçim, Türkçe harf, emoji ve yarım percent için beklenen davranışı yaz. Boş seçimi tüm mesaja genişletme; belirsiz byte/String konumunu sessizce kabul etme.

</details>


## Kaynak ve doğrulama

30 Ekim 2026 kamu belgelerine dayalı özgün anlatım. Burp içinde import, script çalıştırma veya extension yükleme yapılmadı. Bu notun örnekleri açıklama amaçlıdır; AP07 yerel Java testlerinin sınırı ayrıca yazılıdır. Kullanıcının ürün sürümü, lisansı ve öğrenme durumu bilinmiyor.

- [Custom actions writing guide](https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas/creating/writing-custom-actions/writing-guide)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas/creating/writing-custom-actions/writing-guide)
