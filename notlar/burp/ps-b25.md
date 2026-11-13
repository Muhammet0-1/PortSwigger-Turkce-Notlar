---
id: ps-b25
title: Insertion point ile doğru veri katmanını sınamak
tur: ders
seviye: orta
on_kosullar:
- B23
- B08
- PF02
kaynaklar:
- https://portswigger.net/burp/documentation/scanner/auditing
- https://portswigger.net/burp/documentation/desktop/testing-workflow/scanner-manual-testing
- https://portswigger.net/burp/documentation/desktop/running-scans/results/audit-items/insertion-points
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Professional / DAST; masaüstü UI adımları Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B23](ps-b23.md), [B08](ps-b08.md), [PF02](../temeller/ps-pf02.md)

**Seviye:** orta  
**Edition:** Professional / DAST; masaüstü UI adımları Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Insertion point ile doğru veri katmanını sınamak

## Öğrenme hedefi

[B23 - Scanner görevini crawl audit ve izin kapsamına ayırmak](ps-b23.md) ve [B08 - Message editor ve Inspector ile temsil bayt ayrımı](ps-b08.md) sonrasında request içindeki değiştirilecek mantıksal değer ile onu taşıyan encoding katmanlarını ayır. Scanner Professional/DAST'tadır; manuel seçili alan arayüzü Professional'a aittir. Aşağıdaki metinler payload değil, zararsız temsilî alan değerleridir.

## Mantıksal değer ve teldeki gösterim

Insertion point, Scanner'ın test girdisi yerleştirdiği konumdur. Tipi encoding davranışını etkiler; iç içe veri katmanları ayrı noktalar oluşturabilir. Parametrenin başka konuma taşınması da ayrı audit yüzeyi yaratabilir. [Insertion points](https://portswigger.net/burp/documentation/scanner/auditing#insertion-points).

Özgün istek modelimizde `prefs` adlı alan, Base64 içinde JSON taşıyor olsun:

```text
Dış form alanı: prefs=<Base64 ile taşınan JSON>
İç belge: {"theme":"blue","panel":"small"}
Deney değişikliği: yalnız theme -> green
```

Doğru deney, iç JSON'u geçerli tutar, sonra dış kodlamayı yeniden kurar. Bütün Base64 metnini `green` yapmak farklı bir deneydir: parser'ın bozuk biçim reddini ölçebilir. Hata yanıtı çıkması, theme işlevindeki güvenlik kontrolünün çalıştığını kanıtlamaz; istek o işleve hiç ulaşmamış olabilir.

## Seçili alanın sınırını gerekçelendir

Professional mesaj editöründe seçili alanı scan insertion point yapmak, Scanner'ı elle tanımlanan girdilere daraltabilir. Birden çok alan Intruder işaretleriyle tanımlanabilir; Scanner bunları ayrı ayrı test eder. Standart dışı yapılar da bu yaklaşımla ele alınır. [Manuel testle birleştirme](https://portswigger.net/burp/documentation/desktop/testing-workflow/scanner-manual-testing#scanning-user-defined-insertion-points).

Seçim JSON tırnağını kapsarsa değer değişiminin yanında sözdizimini de değiştirir. Tırnak hariç yalnız içerik seçmek bile her protokolde yeterli değildir; escape ve checksum gibi başka bağımlılıklar olabilir. Dersin kontrolü, önce nötr bir değer değişikliğinin uygulamada beklenen anlamı taşıdığını göstermektir. Burada böyle bir canlı kontrol yapılmadı.

## Ağaçta görünmek audit edilmiş olmak değildir

Professional insertion-point paneli **Detected**, **Moved** ve **Added** gruplarını ayırır. Nested görünüm decoding adımını ve base value'yu gösterebilir. [Panel](https://portswigger.net/burp/documentation/desktop/running-scans/results/audit-items/insertion-points#tree-view). Örnekte dış prefs, iç theme ve başka konuma taşınan prefs aynı semantik alan değildir; ad ve type birlikte okunur.

Özgün karşıörnekte uygulama query'deki `color` değerini kullanıyor, body'dekini yok sayıyor. Query→body taşınmış istekte sonuç değişmiyorsa bu tek başına bir koruma atlatması değildir; taşınan değerin işlenmediği daha basit açıklamadır. Hem query hem body varken öncelik ayrıca belirsizdir. Önce tüketilen konumun kontrollü gözlemi gerekir.

## Katman kontrol çizelgesi

| Kontrol | Beklenen anlam | Yanlış yorum |
|---|---|---|
| Özgün blue | Geçerli temel istek | Her iç alan test edildi |
| İç theme=green | Aynı şema, değişen değer | Bütün JSON değiştirildi |
| Bilerek bozuk dış biçim | Parser reddi kontrolü | Güvenlik kontrolü doğrulandı |
| Aynı değer başka konumda | Tüketici önceliği araştırması | Otomatik bypass |

Kontrol amaçları farklıdır; sonuç tablosuna “200/400” dışında hangi işlevin çalıştığı eklenir. Bir response farkı, doğru iç değerin işlendiğini göstermiyorsa audit kapsamına dair iddia sınırlı kalır.

<details><summary>Üç alıştırma ve çözüm</summary>

1. Base64 dış değerini düz metne çevirdin; 400 geldi. İç theme doğrulaması test edildi mi? Belirsiz; dış parser reddetmiş olabilir.
2. İki elle tanımlı nokta birlikte mi değiştirilir? Kaynak Scanner'ın bunları ayrı test ettiğini söylüyor; çok alanlı iş mantığı ayrıca modellenir.
3. Nested şemayı çiz ve üç kontrol yaz: özgün geçerli, tek iç değer değişikliği, bozuk dış gösterim. Bunların ayrılması, taşıma hatası ile uygulama davranışını ayırır.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde kamu belge gövdeleri okunarak özgün eğitim sentezi yazıldı. Burp açılmadı; tarama, login, health check veya OAST etkileşimi çalıştırılmadı. Örnekler tasarım ve açıklama amaçlıdır. Yerel ürün sürümü, lisans ve kullanıcı öğrenme durumu bilinmiyor.

- [Auditing](https://portswigger.net/burp/documentation/scanner/auditing)
- [Complementing your manual testing with Burp Scanner](https://portswigger.net/burp/documentation/desktop/testing-workflow/scanner-manual-testing)
- [Viewing insertion points](https://portswigger.net/burp/documentation/desktop/running-scans/results/audit-items/insertion-points)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/scanner/auditing)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/testing-workflow/scanner-manual-testing)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/running-scans/results/audit-items/insertion-points)
