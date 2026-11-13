---
id: ps-b54
title: DAST issue durumunda insan kararı kural kapsamı ve geri alma
tur: ders
seviye: orta
on_kosullar:
- B29
- B49
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/reference/issue-statuses
- https://portswigger.net/burp/documentation/dast/user-guide/reference/issue-management-rules
- https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/managing-issues
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B29](ps-b29.md), [B49](ps-b49.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST issue durumunda insan kararı kural kapsamı ve geri alma

## Hedef ve ön koşul

[B29 - Scanner bulgusunu confidence ve karşı kontrollerle değerlendirmek](ps-b29.md) ve [B49 - DAST kullanıcı grup rol ve site izinlerini birlikte modellemek](ps-b49.md) sonrasında scanner'ın gözlemiyle ekibin triage kararını ayır. Cloud/self-hosted güncel issue yönetimi kaynakları kullanıldı. Hiçbir gerçek bulgunun status veya severity alanı değiştirilmedi; aşağıdaki issue kayıtları sentetiktir.

## Görünen durum iki kaynaktan gelir

Scanner New, Present, Regressed, Fixed (confirmed), Inconclusive gibi durumlar üretir; ekip False positive, Accepted risk, Verified risk veya Fixed (unconfirmed) seçebilir. İnsan durumu genelde görünür; scanner düzeltmeyi doğruladığında Fixed (confirmed) öncelik kazanır. [Durum modeli](https://portswigger.net/burp/documentation/dast/user-guide/reference/issue-statuses). Bir kullanıcının Verified risk seçmesi, bu eğitim sisteminde bağımsız teknik doğrulama yapılmış olduğu anlamına gelmez.

Özgün tabloda I1 otomatik aday, I2 ekipçe kabul edilen risk, I3 düzeltildiği söylenen ama yeniden test edilmemiş issue olsun. I2 “yanlış alarm” değildir; risk var kabul edilmiştir. I3 de scanner tarafından confirmed sayılmaz. Karar gerekçesi, kanıt ve onaylayan rol ayrı kaydedilirse aynı renk/etiket farklı anlamlara gelmez.

## Kural tek kayıttan daha geniş etki taşır

False positive veya Accepted risk geniş scope ile seçildiğinde aynı site/type için kural oluşabilir. URL kapsamı origin ve path eşleşmesine dayanır, farklı insertion point'leri de içerebilir; site çapı kural sonraki yolları da etkiler. [Kural kapsamı](https://portswigger.net/burp/documentation/dast/user-guide/reference/issue-management-rules#what-a-rule-applies-to). Bu nedenle tek parametreye ait gerekçeyi bütün endpoint'e otomatik yaymak dikkatle değerlendirilmelidir.

Özgün örnekte `/ara` yolundaki `etiket` alanında adayın yanlış olduğu gösterilmiş, `aciklama` alanı henüz incelenmemiş olsun. Aynı URL/type kuralı iki insertion point'i kapsayabilir. Tek alanın kontrolünü bütün URL için kanıt saymak değerlendirilmemiş kaydı görünmezleştirebilir. En dar gerekçelendirilmiş scope ve açık not, bu genişlemeyi önlemeye yardım eder.

## Dashboard ve CI etkisi kararın parçasıdır

False positive kayıtları dashboard istatistiklerinden çıkar; False positive ve Accepted risk CI build'ini başarısız kılmaz. Bulk değişiklik yalnız seçilen kayıtları değiştirir, kural yaratmaz. [Issue yönetimi](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/managing-issues). Daha yeşil grafik her zaman uygulama kodunun düzeldiği anlamına gelmez; triage politikası değişmiş olabilir.

Sentetik önce/sonra tabloda on adaydan altısı accepted risk'e çevrilmiş, kod sürümü aynı kalmış olsun. Politika eşiği değişebilir; teknik açıkların sayısı aynı kalmış olabilir. Rapor bu işlemi “altı açık giderildi” diye anlatmamalıdır. Karar tarihi, gerekçe ve uygulanma kapsamı trend yorumuna eşlik eder.

## Kural silmek eski değişiklikleri geri döndürmez

Kural silinince gelecekte uygulanması durur; daha önce değişen issue durum/severity değerleri otomatik geri alınmaz. Severity kuralını sonraki scan override edemez. [Kural yaşam döngüsü](https://portswigger.net/burp/documentation/dast/user-guide/reference/issue-management-rules#viewing-and-deleting-rules). Geri alma planı yalnız kuralı silmeyi değil etkilenmiş kayıtları da değerlendirmeyi içerir.

Özgün geri alma listesi kural kimliği, eşleşen kayıtlar, önceki gerekçe ve yeni karar alanlarından oluşur. “Kural silindi, her şey varsayılana döndü” cümlesi belgelenen davranışa uymaz. Bu derste değişiklik yapılmadığından liste yalnız tasarımdır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Accepted risk ile false positive aynı mı? Hayır; ilki gerçek riskin kabulünü, ikincisi adayın zafiyet olmadığını ifade eder.
2. Bir insertion point yanlış alarm. URL kuralı yalnız onu mu etkiler? Hayır; aynı origin/path/type içindeki başka insertion point'ler de kapsamda olabilir.
3. Kural silme için etkilenen kayıtlar çizelgesi kur. Gelecek eşleşmeyi durdurmak ile geçmiş durumları düzeltmek ayrı adımlardır.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Issue statuses](https://portswigger.net/burp/documentation/dast/user-guide/reference/issue-statuses)
- [Issue management rules](https://portswigger.net/burp/documentation/dast/user-guide/reference/issue-management-rules)
- [Managing issues in Burp Suite DAST](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/managing-issues)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/reference/issue-statuses)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/reference/issue-management-rules)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/managing-issues)
