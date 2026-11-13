---
id: ps-e07
title: Java custom check için pasif sözleşme ve kanıt modeli
tur: ders
seviye: orta
on_kosullar:
- E06
- B29
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks
- https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/creating/writing-guide
- https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/testing
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; Montoya API referansı 2026.7
edition: Professional; DAST ayrı yönetim belgelerine bağlı
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [E06](ps-e06.md), [B29](../burp/ps-b29.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Professional; DAST ayrı yönetim belgelerine bağlı  
**Ürün sürümü:** Belge kontrolü 2026-10-30; Montoya API referansı 2026.7  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Java custom check için pasif sözleşme ve kanıt modeli

## Hedef ve ön koşullar

[E06 - BCheck dilinde akış kapsamı ve rapor durmasını modellemek](ps-e06.md) ve [B29 - Scanner bulgusunu confidence ve karşı kontrollerle değerlendirmek](../burp/ps-b29.md) sonrasında Java custom check'in veri yokluğu, kontrol kapsamı ve issue raporunu doğru ayır. Masaüstü custom-check editörü Professional'dır. AP07 bir Scanner check değildir; bu ders sonraki AP08 için ön koşul oluşturur, AP08 tamamlandı iddiası içermez.

## Type ile tetikleme kapsamı ayrı seçimdir

Custom check Java veya BCheck olarak kütüphanede tutulabilir. Java kontrolünde active/passive, host/request/insertion-point kapsamı ve Collaborator kullanımı ayrı seçilir; insertion-point seçeneği active içindir. Passive mevcut mesajı inceler, active yeni istek gönderir. [Custom scan checks](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks) ve [writing guide](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/creating/writing-guide#choosing-the-right-check-type).

Özgün eğitim sözleşmesi, `X-Training-Flag` değerinin yalnız `on` olmasını beklesin. Bu check bir HTTP mesajını inceleyebilir; her insertion point'e yeni istek göndermesi gerekmez. İhtiyacın yalnız mevcut header olması, ağ üretmeyen dar çekirdek tasarımını mümkün kılar.

## Yanıt yokluğu ayrı sonuçtur

Response kullanan check önce yanıt varlığını denetler; yalnız request kullanan kontrol için aynı ön koşul gerekmeyebilir. Sonuç `AuditResult` ile döner; boş sonuç issue bulunmadığını bildirir. Her check için iki dakikalık sınır belgelenmiştir. [Structure ve performing checks](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/creating/writing-guide).

Özgün modelimizde “yanıt yok”, “yanıt var ama marker yok” ve “marker var” üç farklı gözlem durumudur. Burp'e ikisi de boş issue olarak dönebilse bile iç test raporunda nedenleri ayrılabilir. Timeout veya eksik veri, uygulama savunmasının başarılı olduğuna dönüştürülmez. Aynı şekilde algoritmanın sınırlı çalışması için döngü ve veri boyutu test edilir; platform timeout'una güvenerek sınırsız işlem yazılmaz.

## Issue oluşturmak etki icat etmek değildir

Issue alanları URL, severity, confidence, açıklama ve kanıt mesajlarını taşır. URL raporun görünmesi için gereklidir; HTML içerebilen metin alanlarına güvenilmeyen veriler encode edilmelidir. [Reporting results](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/creating/writing-guide#reporting-results).

Marker örneği yalnız eğitim protokolünün gözlemidir; High/Certain yazmak onu kritik zafiyete dönüştürmez. Özgün karşıörnekte body içindeki bir kod örneği aynı header adını içeriyor. Tüm response üzerinde substring aramak yanlış aday üretir. Header adı büyük-küçük harf farkları, boş değer ve tekrarlı alanlar fixture ile ele alınmalıdır; duplicate alanları sessiz birleştirmek uygulama sözleşmesini gizleyebilir.

## Test editörünün de trafik anlamı vardır

Custom-check test editörü seçili mesajları uygular; sonuçta gönderilen request sayısı, issue ve hata görülür. Ayrı test scan'inde built-in, extension ve custom kontrollerin seçimi ayrıca düzenlenir. [Testing custom checks](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/testing). “Run test” düğmesi her check için ağsız bir unit test anlamına gelmez; active kod yeni istek üretebilir.

Bu çalışmada yalnız kaynak okundu. İlk güvence saf karar fonksiyonunun fixture testidir; sonraki Burp editör testi ayrı doğrulama aşamasıdır. Birinin başarılı olması diğerinin yapılmış sayılmasını sağlamaz. Kanıt modeli test sayısını, koşullarını ve hangi katmana ait olduğunu yazar.

<details><summary>Alıştırmalar ve çözümler</summary>

1. Response yokken body kontrolüne devam edilir mi? Hayır; veri yokluğu temiz biçimde ele alınır, geçersiz çağrı yapılmaz.
2. Eğitim header'ı eksik. Otomatik High issue mu? Hayır; tanımlı iş etkisi yok, gözlem ile etki ayrılır.
3. Pozitif, header yok, yalnız body'de marker, boş değer, duplicate ve response yok fixture'larını tasarla. Bu altı durum basit substring yaklaşımının yanlışlıklarını ve belirsizliklerini görünür kılar.

</details>


## Kaynak ve doğrulama

30 Ekim 2026 kamu belgelerine dayalı özgün anlatım. Burp içinde import, script çalıştırma veya extension yükleme yapılmadı. Bu notun örnekleri açıklama amaçlıdır; AP07 yerel Java testlerinin sınırı ayrıca yazılıdır. Kullanıcının ürün sürümü, lisansı ve öğrenme durumu bilinmiyor.

- [Custom scan checks](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks)
- [Custom scan checks writing guide](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/creating/writing-guide)
- [Testing custom scan checks](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/testing)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/creating/writing-guide)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/testing)
