---
id: ps-e09
title: Custom Check kaydı kanıt kimliği ve tekrar birleştirme
tur: ders
seviye: orta
on_kosullar:
- E07
- AP08
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/creating/passive-worked-example
- https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/creating
- https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/testing
- https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/scanner/scancheck/PassiveScanCheck.html
- https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/scanner/Scanner.html
- https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/scanner/audit/issues/AuditIssue.html
- https://central.sonatype.com/artifact/net.portswigger.burp.extensions/montoya-api/2026.7
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Montoya2026.7; belge kontrolü2026-10-30
edition: Professional Scanner API
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [E07](ps-e07.md), [AP08](../uygulamalar/ps-ap08.md)

**Seviye:** orta  
**Edition:** Professional Scanner API  
**Ürün sürümü:** Montoya2026.7; belge kontrolü2026-10-30  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Custom Check kaydı kanıt kimliği ve tekrar birleştirme

## Öğrenme hedefi

[E07 - Java custom check için pasif sözleşme ve kanıt modeli](ps-e07.md) ve [AP08 - Yerel Lab için Pasif Custom Scan Check](../uygulamalar/ps-ap08.md) üzerinden custom check kaydı, rapor üretimi ve tekrar birleştirmenin farklı sorumluluklar olduğunu açıkla. Bu ders Java interface/constructor, immutable veri ve fixture testine giriş düzeyi bilgi ister. Masaüstü Scanner API Professional'dır.

## Kayıt scan başlatmak değildir

Güncel Montoya, active ve passive check'leri ayrı kayıt metotlarıyla alır; eski registerScanCheck metodu deprecated'dir. PassiveScanCheck'in PER_INSERTION_POINT ile kaydı uygun değildir; AP08 PER_REQUEST kullanır. [Scanner](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/scanner/Scanner.html). Check kaydı onu çağrılabilir kılar; kendi başına crawl veya audit başlatmaz.

Özgün karşıörnekte bir extension initialize içinde ayrıca startAudit çağırıyor. Kullanıcı yalnız eklenti yüklediğini düşünürken yeni iş başlamış olur. AP08 bu eylemi içermez; fake kayıt testi registerPassiveScanCheck dışında Scanner çağrısını reddeder. Bu test mevcut adaptörün sınırını kontrol eder, kurulu bütün eklentilerin trafiğini değerlendirmez.

## Inline script ile derlenmiş adaptör ayrımı

Custom scan checks library Java script ve BCheck tanımlarını destekler. [Creating checks](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/creating). AP08 ise tam extension'ın sunduğu check'tir. Aynı iş fikri farklı paketleme yoluyla sunulabilir; import edilen dosya türü, editör ve test komutu aynı olmaz.

Özgün öğrenci hatası: package/import/class içeren tam Java dosyasını Bambda gövdesine yapıştırmak. Başarısız derleme algoritmanın yanlışlığını göstermeyebilir; beklenen çalışma bağlamı yanlıştır. Ters hata da kısa script gövdesini javac'e tam compilation unit gibi vermektir. Önce hangi katmanın eksik olduğunu belirlemek daha yararlıdır.

## Kanıtın kimliği korunmalı

Issue oluştururken yalnız açıklama değil, hangi base request/response çiftine dayandığı da taşınır. [AuditIssue](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/scanner/audit/issues/AuditIssue.html). AP08 testinde factory'ye aktarılan evidence'ın incelenen nesneyle aynı olması kontrol edilir. Başka sekmenin yanıtını yanlışlıkla rapora bağlamak, doğru tespit mantığıyla bile yanlış kanıt üretir.

Özgün tasarımda dinamik header değeri HTML açıklamaya yerleştirilmez; sabit ve dar bir gözlem yazılır. Bir etki gösterilmediği için INFORMATION seçilir. CERTAIN yalnız tam marker gözleminin kesinliğidir. Bu nedenle rapor dili “debug header görüldü” ile sınırlıdır; marker, secret açığa çıkması demek değildir.

## Consolidation bilgi kaybına dönüşmesin

PassiveScanCheck consolidation callback'i aynı URL path'indeki adayların tekrar olup olmadığını seçmeye yarar. [PassiveScanCheck](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/scanner/scancheck/PassiveScanCheck.html). AP08 ad+tam URL+açıklama aynıysa eski kaydı tutar; fark varsa iki kaydı korur. Bu uygulamaya özgü kuraldır, her custom check için evrensel reçete değildir.

Özgün karşıörnekte yalnız host'a göre birleştirme, farklı path'lerdeki iki bağımsız gözlemi kaybedebilir. Diğer uçta hiçbir şeyi birleştirmemek aynı gözlemin yüzlerce kopyasını üretebilir. Beklenen birleştirme anahtarı, hangi bağlamın değişince yeni bilgi oluştuğuna göre seçilir. Tekrar sayısı etki veya confidence artışı sayılmaz.

## Doğrulama katmanını raporla

AP08 factory seam'i gerçek static factory'leri host dışında çağırmadan metadata akışını test eder. Bunun karşılığı açık sınırlılıktır: gerçek Burp issue render ve Scanner callback sırası denenmedi. Tam kaynak `--release21 -Werror` ile derlendiği için API imzaları kontrol edildi. Derleme hatası yeni API uyarlamasını yakalayabilir, ancak host davranışını tek başına ispatlayamaz.

<details><summary>Üç görev ve gerekçeli çözüm</summary>

1. Kayıt çağrısı başarılı; scan başlatıldı mı? Hayır; ayrı çağrı veya kullanıcı görevi gerekir.
2. Aynı host'taki farklı path gözlemlerini tek kayda indirmek her zaman doğru mu? Hayır; bağlam bilgisi kaybolabilir. Anahtar, gözlemin semantiğine göre tasarlanır.
3. Rapor tablosuna input identity, karar, severity/confidence, evidence identity ve consolidation sonucu ekle. Bu alanlar doğru algılama ile yanlış kanıt bağlamayı birbirinden ayırır.

</details>

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/creating/passive-worked-example)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/creating)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/testing)
- [portswigger.github.io](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/scanner/scancheck/PassiveScanCheck.html)
- [portswigger.github.io](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/scanner/Scanner.html)
- [portswigger.github.io](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/scanner/audit/issues/AuditIssue.html)
- [central.sonatype.com](https://central.sonatype.com/artifact/net.portswigger.burp.extensions/montoya-api/2026.7)
