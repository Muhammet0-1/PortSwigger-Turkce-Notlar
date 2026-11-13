---
id: ps-b33
title: Decoder ile katman sırasını ve özgün baytları korumak
tur: ders
seviye: orta
on_kosullar:
- PF02
- B08
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/decoder
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community Edition
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF02](../temeller/ps-pf02.md), [B08](ps-b08.md)

**Seviye:** orta  
**Edition:** Professional ve Community Edition  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Decoder ile katman sırasını ve özgün baytları korumak

## Hedef ve ön koşul

[PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md) ve [B08 - Message editor ve Inspector ile temsil bayt ayrımı](ps-b08.md) sonrasında bir değerin görünen biçimi, taşıma encoding'i ve uygulamanın kullandığı anlam arasındaki ilişkiyi kaydet. Decoder iki masaüstü edition'da bulunur. Buradaki değerler sentetik; gerçek cookie veya token taşınmadı. Çalışmanın hedefi okunabilir bir metne ulaşmaktan önce, dönüşümü geri izlenebilir tutmaktır.

## Dönüşüm zinciri bir varsayımlar kaydıdır

Decoder her dönüşüm için yeni panel açar; seçili kısım varsa işlem o alana uygulanabilir. Text ve Hex görünümleri farklı inceleme düzeyleri sağlar. Smart decode tanıdığı encoding'leri sezgisel olarak çözer ve yanılabilir. [İşlemler](https://portswigger.net/burp/documentation/desktop/tools/decoder#operations). Otomatik görünen bir sonuç, uygulamanın gerçekten o sırayla decode ettiğinin kanıtı değildir.

Özgün masa başı örneğimiz bir etiket değeridir:

```text
Ham alan: %26lt%3Bmavi%26gt%3B
URL çözümü: &lt;mavi&gt;
HTML entity çözümü: <mavi>
```

İlk adımdan önce HTML çözümü denemek bu örnekte entity göremez; daha sonra URL çözülünce hâlâ `&lt;mavi&gt;` kalır. Aynı iki işlem farklı sırada farklı ara sonuç üretir. Panel zincirini kaydetmek bu nedenle yalnız kullanım kolaylığı değil, hipotezin denetlenebilir temsilidir. Bir uygulama HTML entity çözümü hiç yapmıyorsa ikinci panel analistin dönüşümüdür; uygulamaya atfedilemez.

## Düzenleme ile yeniden paketlemeyi ayrı tut

Örnekte mantıksal renk mavi yerine yeşil seçilecek olsun. Dönüşüm yönünü tersine kurmak, önce HTML sonra URL biçimi üretmek anlamına gelir. Fakat encoder aynı anlamı farklı baytlarla temsil edebilir: hex harflerinin büyüklüğü, boşluk biçimi veya entity seçimi değişebilir. “Decode sonucu eşit” ile “ham mesaj birebir eşit” iki farklı kontrol sorusudur.

Bir imza, MAC veya checksum ham temsilin belli parçasına bağlıysa aynı görünür değeri veren yeni encoding geçersiz olabilir. Decoder'ın dönüşümü kriptografik doğrulamayı yeniden üretmez. Hash işlemi de decode işlemi değildir; hash çıktısını ters yönde özgün veriye çeviren genel bir adım yoktur. Bu ayrımlar sayesinde biçim hatasıyla uygulama doğrulamasını karıştırmayız.

## Seçim sınırı küçük bir deneyin parçasıdır

Sentetik `etiket=%26lt%3Bmavi%26gt%3B&sayfa=2` dizisinde yalnız etiket değerini seçmek ile tüm formu dönüştürmek aynı işlem değildir. Tüm metni çözmek değer içindeki ayırıcıları da görünür kılabilir. Ardından başka parser'a taşımak alan sınırlarını değiştirebilir. Kontrol defterine seçim başlangıcı, bitişi, işlem sırası ve çıkan baytlar yazılır; gizli veriler yerine zararsız eşdeğerler kullanılır.

Bir hata incelemesinde üç sütun yeterlidir: ham girdinin kopyası, her adımın adı, adım sonu değer. İşleme başlamadan ham kopyayı saklamak, yanlış sezgisel dönüşümden geri dönmeyi mümkün kılar. Ekranda okunabilir görünmesi veya beklenen kelimeyi içermesi tek başına başarı ölçütü değildir.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Yukarıdaki örnekte HTML→URL sırasının son değerini yaz. `&lt;mavi&gt;` kalır; ikinci bir HTML çözümü yapılmadıkça köşeli işaretlere dönüşmez.
2. `%41` ve `A` aynı decode sonucunu veriyor. İmzalı alan için birbirlerinin yerine geçebilir mi? İmzanın hangi baytlara bağlı olduğu bilinmeden söylenemez; anlam eşitliği bayt eşitliği değildir.
3. `etiket=%26amp%3B&sayfa=2` için yalnız değer üstünde iki adımlı dönüşüm çizelgesi hazırla. `%26amp%3B`→`&amp;`→`&`. Dış `&sayfa=2` alan ayırıcısını dönüşüm seçimine katmamak, mantıksal alanı korur.

</details>

Mevcut bağlantı: Decoder Comparer ve Inspector (bu derleme dışında)

## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Burp Decoder](https://portswigger.net/burp/documentation/desktop/tools/decoder)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/decoder)
