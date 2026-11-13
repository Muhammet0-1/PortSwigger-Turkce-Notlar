---
id: ps-b34
title: Comparer ile gözlenen farkı nedensel farktan ayırmak
tur: ders
seviye: orta
on_kosullar:
- PF10
- B06
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/comparer
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community Edition
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF10](../temeller/ps-pf10.md), [B06](ps-b06.md)

**Seviye:** orta  
**Edition:** Professional ve Community Edition  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Comparer ile gözlenen farkı nedensel farktan ayırmak

## Hedef ve ön koşul

[PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md) ve [B06 - Repeater ile tek değişkenli istek deneyi](ps-b06.md) sonrasında iki HTTP mesajı arasındaki farkın hangi deney değişkenine bağlanabildiğini değerlendir. Comparer Professional ve Community'de bulunur. Araç karşılaştırır; iş kuralını, hesabı veya testin izin durumunu kendiliğinden bilmez. Bu derste hiçbir istek yeniden gönderilmedi.

## Kelime ve bayt farklı sorulara yanıt verir

Words karşılaştırması boşluklarla ayrılmış parçalar üzerinde, Bytes karşılaştırması bayt düzeyinde düzenleme farklarını çıkarır. Bayt analizi daha maliyetlidir. Sonuç görünümündeki ekleme, silme ve değiştirme işaretleri veriyi hizalar; bir güvenlik hükmü üretmez. [Comparer kontrolleri](https://portswigger.net/burp/documentation/desktop/tools/comparer#controls).

Özgün örnekte iki JSON belgesi yalnız `{"renk":"mavi","adet":2}` ve `{"renk":"mavi","adet":3}` olsun. Boşluk bulunmadığından kelime temelli görünüm uzun bir parçayı değiştirilmiş gösterebilir. Bayt düzeyi değişen rakamı daraltır. Diğer taraftan uzun bir metinde iki paragrafın yer değiştirmesi bayt görünümünde çok gürültülü olabilir. İnceleme düzeyini veri yapısına ve soruya göre seçeriz.

## Önce aynı koşulun oynaklığını öğren

Aynı sentetik işlem için yanıtları şöyle tasarlayalım:

| Kayıt | Hesap ve istek | Değişken alanlar | İşlev sonucu |
|---|---|---|---|
| A1 | Okuyucu A, nesne A | Saat 10:00, iz kimliği X | İzinli |
| A2 | Okuyucu A, nesne A | Saat 10:01, iz kimliği Y | İzinli |
| B1 | Okuyucu A, nesne B | Saat 10:02, iz kimliği Z | Reddedildi |

A1↔A2 karşılaştırması saatin ve iz kimliğinin normal gürültü olduğunu gösteren bir kontrol tasarımıdır. A2↔B1 farkı ise hesap sabitken nesne değişiminin etkisini araştırır. A1 ile rastgele başka bir hesabın yanıtını kıyaslamak birden fazla değişkeni aynı anda değiştirir; sonuç yönünü açıklamak zorlaşır. Buradaki satırlar gerçek uygulama bulgusu değildir.

## Normalizasyon delili değiştirebilir

Saat ve iz kimliğini çalışma kopyasında maskelemek işlev farkını görünür kılabilir. Ancak önce ham kayıt saklanır, maskeleme kuralı yazılır. Örneğin tüm sayıları silen kural yalnız zamanı değil nesne kimliğini, miktarı ve hata kodunu da siler. “Normalize yanıtlar aynı” iddiası, aşırı geniş kuralın önemli farkları yok etmesinden kaynaklanabilir.

Uzunluk farkı da aynı sınıra sahiptir. `izin yok` yerine başka dilde hata mesajı gelmesi uzunluğu değiştirir; başka hesaba ait veri görülmesi de değiştirebilir. Aynı sayısal farkın anlamını yanıtın hangi bölümünün değiştiği belirler. Status code, yönlendirme, içerik ve hesap bağlamı birlikte değerlendirilir.

## Karşılaştırma seçimini denetlenebilir kaydet

İki tabloda da tüm öğeler bulunur; her birinden ayrı mesaj seçilir. Yanlışlıkla aynı öğeyi iki tarafta seçmek sıfır fark üretebilir. [Seçim ve sonuç](https://portswigger.net/burp/documentation/desktop/tools/comparer#carrying-out-comparisons). Defterde A1/A2/B1 gibi sabit etiketler, özgün araç ve istek zamanı tutulursa görüntüdeki iki panelin hangi olaya karşılık geldiği anlaşılır. Kopyalama işlemi bağımsız ikinci gözlem oluşturmaz.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. İki yanıtın uzunluğu 40 bayt farklı. Yetki hatası kanıtlandı mı? Hayır; farkın hangi alanda olduğu ve kontrollü değişkenle ilişkisi bilinmiyor.
2. Tüm rakamları silen maske neden riskli? Nesne ve miktar farklarını da kaldırabilir. Maskeyi yalnız bilinen oynak alanlara sınırla; ham kopyayı koru.
3. Tablodaki üç satır için karşılaştırma planı yaz. Önce A1↔A2 normal gürültü, sonra A2↔B1 nesne etkisi; beklenmeyen farkta aynı bağlamlı yeni kontrol gerekir. Comparer bu planı otomatik kurmaz.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Burp Comparer](https://portswigger.net/burp/documentation/desktop/tools/comparer)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/comparer)
