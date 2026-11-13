---
id: ps-b71
title: Target içinde issue tanımını gözlemi ve çalışma eylemini ayırmak
tur: ders
seviye: orta
on_kosullar:
- B66
- B29
- B47
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/target/issue-definitions
- https://portswigger.net/burp/documentation/desktop/tools/target/site-map
- https://portswigger.net/burp/documentation/desktop/tools/target/site-map/workflow-tools
- https://portswigger.net/burp/documentation/desktop/tools/target/analyze-attack-surface
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community; açıkça belirtilen alt işlevler Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B66](ps-b66.md), [B29](ps-b29.md), [B47](ps-b47.md)

**Seviye:** orta  
**Edition:** Professional ve Community; açıkça belirtilen alt işlevler Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Target içinde issue tanımını gözlemi ve çalışma eylemini ayırmak

## Hedef ve ön koşul

[B66 - Site map kaydının kaynağını ve istenmişlik durumunu izlemek](ps-b66.md), [B29 - Scanner bulgusunu confidence ve karşı kontrollerle değerlendirmek](ps-b29.md) ve [B47 - Target analyzer ve manual simulator çıktısını doğru kapsamda yorumlamak](ps-b47.md) sonrasında issue kataloğu, belirli bir istek/yanıt kaydı ve sonraki çalışma eyleminin üç ayrı katman olduğunu açıkla. B29 kanıt/önem/güven ayrımını, B47 analyzer/simulator ayrımını işlemişti. Bu not onları tekrar etmek yerine Target arayüzündeki bilgi kaynaklarını birbirine bağlar. Genel Target iki edition'da; Scanner ve elle issue kaydetme gibi belirtilen işlevler Professional koşulundadır.

## Issue definitions hedefe ait bulgu listesi değildir

Issue definitions, Scanner'ın algılayabildiği issue türlerinin açıklama, remediation, references, classification, typical severity ve hexadecimal type index bilgisini sunar. [Tanım kataloğu](https://portswigger.net/burp/documentation/desktop/tools/target/issue-definitions). Katalogda bir türü görmek, açık projedeki uygulamada o türün bulunduğu anlamına gelmez.

Özgün modelimizde katalogda `Tür T` olsun; projede bu türe ait hiçbir HTTP kanıtı yok. Analist yalnız tür açıklamasını okuyarak “hedefte T bulundu” yazarsa tanımı gözleme dönüştürmüş olur. Ters yönde, bir yerel davranış katalogda beklenen adla görünmüyorsa o davranışın güvenli olduğu sonucu da çıkmaz. Katalog, araç destek alanını anlatır; uygulamanın bütün güvenlik özelliklerini kapsayan matematiksel model değildir.

## Typical severity belirli olayın etkisi değildir

Bir türün tipik önem derecesi başlangıç bilgisi sağlar. Özgün iki olay aynı türde olsun: birinde herkese açık deneme verisi, diğerinde farklı tenant'a ait özel kayıt etkileniyor. Tür adı aynı kaldığı halde iş bağlamı farklıdır. Etkiyi yalnız katalog derecesinden kopyalamak bu farkı kaybettirir. Gerçek uygulama, erişim koşulu ve veri kapsamı ayrıca belirlenmelidir.

Type index de occurrence kimliği olarak yorumlanmamalıdır. Türün sınıflandırılması ile belirli istek/yanıt çiftinin ne zaman ve hangi bağlamda gözlendiği farklı alanlardır. Kendi kayıt şemamızda `tür`, `gözlem ID`, `kaynak mesaj`, `kimlik bağlamı`, `yorum` ve `doğrulama durumu` ayrılır. Bu ayrım tekrar kayıtlarını ve farklı endpoint'lerdeki benzer davranışları birleştirirken kayıp yaratmayı önler.

## Site map issue kaydı ham kanıta geri bağlanır

Issues pane seçili öğelerin issue ayrıntılarını, advisory ve dayanak request/response çiftlerini gösterir. Önem/güven düzenlenebilir; silinen issue yeniden keşfedilirse tekrar raporlanabilir. [Issue kaydı](https://portswigger.net/burp/documentation/desktop/tools/target/site-map#issues-pane). Bir etiketi değiştirmek veya silmek uygulamanın güvenlik davranışını değiştirmez.

Özgün senaryoda bir yanlış pozitif yorumuna ulaşıldıysa bunun gerekçesi korunmalıdır: hangi kontrol, hangi beklenen davranış ve hangi kanıt? Sadece ekranı temizlemek, sonraki incelemeyi aynı soruya döndürebilir. Benzer biçimde elle Record an issue ile kayıt açmak, bağımsız doğrulama kapısının otomatik geçildiğini göstermez. Bu işlev rapor verisini düzenler; doğrulanmış etkiyi kendiliğinden üretmez.

## Menü eylemleri farklı sonuçlar doğurur

Site map menüsü scope düzenleme, başka araca gönderme, mevcut mesajı kaydetme, yeniden isteme, scan ve kayıt silme gibi ayrı etkiler taşır. Delete items seçili öğeyi kalıcı kaldırır; display filter yalnız gizler. Save items XML içinde mesajlar ve metadata tutar. [Çalışma eylemleri](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/workflow-tools).

Kendi çalışma listemizde “sonra bakılacak” bir kayıt için annotation eklemek, silmekten farklıdır. Öğeyi Organizer'a göndermek inceleme düzeni kurabilir; Repeater'a göndermek ise sadece hazırlık, oradan Send yapmak yeni trafik olur. Bir menü adımının ağ etkisini, veri etkisini ve kanıt etkisini ayrı yazmak yanlışlıkla yeniden isteme veya kanıt silme hatalarını azaltır. Bu ders herhangi bir menü eylemini çalıştırmaz.

## Önceliklendirme gözlem kapsamını korur

Attack surface analizi mevcut Proxy history ve site map'in içerik, filtre ve notlarıyla çalışma planı kurar. [Yüzey analizi](https://portswigger.net/burp/documentation/desktop/tools/target/analyze-attack-surface). Kendi üç satırlı planımızda dosya indirme, profil ve durum değiştiren form bulunsun. Satırların her birine bilinmeyen kimlik/nesne ilişkisi, beklenen etki ve gerekli sonraki kontrollü adım yazılır. En çok issue simgesi görünen dalı tek başına öncelik saymak, hiç keşfedilmemiş kritik akışı gözden kaçırabilir.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Issue definitions içinde High tür var. Projede High bulgu var mı? Katalog bunu söylemez; belirli gözlem ve kanıt gerekir.
2. Delete items ile görünüm filtresi aynı mı? Hayır; biri kaydı kalıcı kaldırır, diğeri görünümü seçer.
3. Tek bir sentetik bulgu kaydı tasarla. Türü, benzersiz gözlem ID'sini, mesaj çiftini, rol/nesne bağlamını ve doğrulama durumunu ayrı tut. Böylece katalog bilgisini olay kanıtıyla karıştırmazsın.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Issue definitions](https://portswigger.net/burp/documentation/desktop/tools/target/issue-definitions)
- [Site map](https://portswigger.net/burp/documentation/desktop/tools/target/site-map)
- [Site map workflow tools](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/workflow-tools)
- [Analyzing the attack surface](https://portswigger.net/burp/documentation/desktop/tools/target/analyze-attack-surface)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/target/issue-definitions)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/target/site-map)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/workflow-tools)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/target/analyze-attack-surface)
