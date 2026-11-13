---
id: ps-b26
title: Audit bütçesini hız doğruluk ve atlanan kapsamla okumak
tur: ders
seviye: orta
on_kosullar:
- B25
- PF10
- B15
kaynaklar:
- https://portswigger.net/burp/documentation/scanner/scan-configurations/audit-settings
- https://portswigger.net/burp/documentation/desktop/running-scans/results/audit-items/insertion-points
- https://portswigger.net/burp/documentation/scanner/scan-configurations/crawl-settings
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Professional / DAST; masaüstü UI adımları Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B25](ps-b25.md), [PF10](../temeller/ps-pf10.md), [B15](ps-b15.md)

**Seviye:** orta  
**Edition:** Professional / DAST; masaüstü UI adımları Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Audit bütçesini hız doğruluk ve atlanan kapsamla okumak

## Hedef ve ön koşul

[B25 - Insertion point ile doğru veri katmanını sınamak](ps-b25.md) sonrasında “scan tamamlandı” ile “bütün olası girdiler bütünüyle incelendi” arasındaki farkı yazılı kanıtla açıklayabil. Scanner ayarları Professional/DAST; insertion point durum paneli Professional içindir. Bu ders herhangi bir scan profili uygulamaz.

## Hız ile karar eşiği farklı ayarlardır

Audit speed denenen varyasyonların derinliğini; audit accuracy belirli dolaylı bulgular için tekrarlanan kontrolleri etkiler. False positive azaltma daha çok tekrar kullanabilir, fakat tutarsız gerçek sorunları kaçırma olasılığını da artırabilir. [Audit strategy](https://portswigger.net/burp/documentation/scanner/scan-configurations/audit-settings#audit-strategy).

Özgün sentetik zaman çizelgesinde sıradan istekler 80, 90 ve 900 ms; aday kontrol 910 ms sürsün. Bir gecikme tek başına nedensellik kurmaz; temel dağılımda benzer sapma zaten vardır. Tekrarlar ve eşlenmiş negatif kontroller gürültüyü ayırmaya yardım eder. Fakat “çok tekrar yaptım” cümlesi aynı yanlış hesabı veya yanlış endpoint'i tekrar etme sorununu çözmez. Eşdeğer bağlam, denemelerin sayısından önce gelir.

## Durum etiketini kapsam kanıtına çevir

Insertion point **Audited**, **Light-audited** veya çeşitli **Skipped** durumlarında olabilir. Limit, nokta tipi, nested seçimi ve tekrarlı davranış gibi nedenler açıkça gösterilir. [Insertion point statuses](https://portswigger.net/burp/documentation/desktop/running-scans/results/audit-items/insertion-points#insertion-point-statuses). Listede görünmesi tek başına full audit kanıtı değildir.

| Temsilî nokta | Durum | Raporlanabilir kapsam cümlesi |
|---|---|---|
| title | Audited | Seçili kontroller kapsamında audit edildi |
| tracking | Light-audited | Sınırlı kontrol uygulandı |
| prefs.theme | Nested devre dışı | Bu iç alan test edilmedi |
| lastField | Limit aşıldı | Bütçe nedeniyle atlandı |

Tablo sentetiktir. Audited satırı da bilinmeyen tüm zafiyetlerin yokluğunu göstermez; kullanılan check kümesi, oturum ve koşullar sınırdır. Sayısal başarı yüzdesinin yanında bu nedenleri taşımak, sonraki elle incelemeyi hedefler.

## Timeout başarısızlığı temiz sonuç değildir

Audit timeout ayarları global değerleri geçersiz kılabilir. Ardışık hatalar noktaların atlanmasına veya görevin durmasına yol açabilir; follow-up pass sayısı yeniden denemeyi etkiler. Toplam scan süresi limiti audit-only ve sürmekteki scan için sunulmaz. [Audit davranışı](https://portswigger.net/burp/documentation/scanner/scan-configurations/audit-settings#audit-behavior).

Özgün örnekte stok servisi kesiliyor; en ilginç üç endpoint timeout oluyor, geri kalanı hızla tamamlanıyor. “Kritik bulgu yok” özeti bu eksikliği gizler. Daha dürüst kayıt, hangi alanların yanıt alınamadığı için değerlendirilmediğini belirtir. Sırf süreyi azaltmak için timeout'u kısaltmak rapordaki güven düzeyini artırmaz.

## Dış kaynak yükleme de ayrı bir kapsam kararıdır

JavaScript analizindeki eksik resource yükleme ve out-of-scope resource seçimi ek ağ temasını etkiler. Browser crawl da dış bağımlılık isteyebilir; dış kaynaklar audit edilmemesi, hiç istek gitmemesi değildir. [Audit JavaScript ayarları](https://portswigger.net/burp/documentation/scanner/scan-configurations/audit-settings#javascript-analysis) ve [browser davranışı](https://portswigger.net/burp/documentation/scanner/scan-configurations/crawl-settings#browser-behavior).

Bu nedenle izin yalnız uygulama host'una verildiyse teknik özelliğin varlığı üçüncü taraf kaynağa yetki sağlamaz. Taslak çalışma, dış bağımlılığı engellemenin kapsamı nasıl daraltacağını ve izin ihtiyacını kaydeder; burada dış servis çağrısı yapılmadı.

<details><summary>Alıştırmalar ve gerekçeli çözümler</summary>

1. Bütün noktalar tabloda var, üçü skipped. Hepsi test edildi mi? Hayır; görünür envanter ile yürütülmüş audit ayrılır.
2. Bir gecikme ve bir timeout aynı kanıt mı? Hayır. Timeout tamamlanmış yanıt süresi değildir; ağ/servis arızası alternatif açıklamadır.
3. Yukarıdaki tabloya check profili, oturum ve hata sütunları ekle. Sonuç cümlesi bu koşulları içerirse “sıfır bulgu” sınırsız güvenlik iddiasına dönüşmez.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde kamu belge gövdeleri okunarak özgün eğitim sentezi yazıldı. Burp açılmadı; tarama, login, health check veya OAST etkileşimi çalıştırılmadı. Örnekler tasarım ve açıklama amaçlıdır. Yerel ürün sürümü, lisans ve kullanıcı öğrenme durumu bilinmiyor.

- [Audit settings](https://portswigger.net/burp/documentation/scanner/scan-configurations/audit-settings)
- [Viewing insertion points](https://portswigger.net/burp/documentation/desktop/running-scans/results/audit-items/insertion-points)
- [Crawl settings](https://portswigger.net/burp/documentation/scanner/scan-configurations/crawl-settings)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/scanner/scan-configurations/audit-settings)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/running-scans/results/audit-items/insertion-points)
- [portswigger.net](https://portswigger.net/burp/documentation/scanner/scan-configurations/crawl-settings)
