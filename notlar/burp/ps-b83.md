---
id: ps-b83
title: DAST yinelenen taramada takvim yapılandırma ve sonuç sürekliliği
tur: ders
seviye: orta
on_kosullar:
- B50
- B55
- B80
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/working-with-scans/manage-scheduled-scans
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud/Self-hosted scheduled scans; gerçek otomasyon oluşturulmadı
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B50](ps-b50.md), [B55](ps-b55.md), [B80](ps-b80.md)

**Seviye:** orta  
**Edition:** DAST Cloud/Self-hosted scheduled scans; gerçek otomasyon oluşturulmadı  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST yinelenen taramada takvim yapılandırma ve sonuç sürekliliği

## Hedef ve ön koşul

[B50 - DAST site ağacında ayar mirası ve etkin yapılandırma](ps-b50.md), [B55 - DAST yeniden test ve trendlerde kaybolan bulgunun anlamı](ps-b55.md) ve [B80 - DAST API tanımında dosya URL ve sürüm kapsamını izlemek](ps-b80.md) sonrasında tekrar eden işin takvimiyle her koşunun fiilî girdisini ve sonucunu ayır. Bu ders DAST Cloud/Self-hosted scheduled scan ekranını konu alır. Hiçbir zamanlanmış görev oluşturulmadı, düzenlenmedi veya silinmedi; kullanıcıya ait otomasyon yoktur.

## Takvim bir sonuç değil yürütme niyetidir

Scheduled scans görünümünde ilk schedule zamanı, recurrence ve next run bilgisi bulunur. Birden çok site/klasör seçilerek schedule oluşturulabilir. [Takvim görünümü](https://portswigger.net/burp/documentation/dast/user-guide/working-with-scans/manage-scheduled-scans#viewing-scheduled-scans). Bu bilgiler güvenlik testinin başarıyla tamamlandığına dair kanıt değildir.

Özgün haftalık kütüphane planında her cuma aynı site incelenecek olsun. Takvimde gelecek cuma görünmesi, o tarihte tokenın geçerli, worker'ın erişilebilir ve uygulama sürümünün aynı olacağını göstermez. Planlanan, başlayan ve biten koşular ayrı kayıtlar olmalıdır. Zamanı gösteren tek ekranı geçmiş tamamlanma raporu yerine kullanmayız.

Bu kaynak sayfası saat dilimi ve yaz saati geçişindeki bütün davranışları tarif etmiyor. Dolayısıyla örneğe kendiliğinden “her zaman UTC” veya “tam 168 saat arayla” gibi kural eklemiyoruz. Gerçek işte gerekli zaman anlamı kullanılan ürün ayarı ve gözlenen koşuyla doğrulanmalıdır; burada bu doğrulama yapılmadı.

## Tekrarlama sınırı açık olmalıdır

Takvim düzenlerken başlangıç ve sıklık yanında sonsuz tekrar, belirli tekrar sayısı veya bitiş tarihi seçilebilir. [Düzenleme](https://portswigger.net/burp/documentation/dast/user-guide/working-with-scans/manage-scheduled-scans#editing-scheduled-scans). Bu seçenekler çalışma yetkisinin süresini kendiliğinden tanımlamaz; hedef izni ayrı sınırdır.

Kendi eğitim planımız iki haftalık kontrollü uygulamaya ait olsun. Sonsuz tekrar seçmek “gerektiğinde kendiliğinden durur” anlamına gelmez. Buna karşılık bitiş tarihi seçmek son koşunun uygulama tarafında ne zaman tamamlandığı veya yan etkilerinin geri alındığı hakkında garanti vermez. Görev yaşam döngüsüyle uygulama işlemi yaşam döngüsünü ayırmak gerekir.

Belirli sayıda tekrarın ilk çalışmayı nasıl saydığı veya bir tarih sınırının dahil olup olmadığı gibi ayrıntılar bu kısa kaynakta açık değilse tahminle ders kuralına dönüştürülmez. Kontrol tablosuna belirsizliği yazmak, görünüşte kesin fakat doğrulanmamış bir takvim hesabından daha değerlidir.

## Schedule aynı kalsa da koşu girdisi değişebilir

Scheduled scan yapılandırması Sites menüsünden düzenlenir. [Yapılandırma](https://portswigger.net/burp/documentation/dast/user-guide/working-with-scans/manage-scheduled-scans#editing-scheduled-scan-configurations). Takvim satırı ile etkin site ayarı farklı düzenleme yüzeyleridir.

Özgün örnekte ilk hafta site kapsamı yalnız listeleme, ikinci hafta ayrıntı işlevlerini de içeriyor olsun. Sonuç sayısının artması yeni güvenlik gerilemesi olabilir, fakat daha geniş gözlem alanı da açıklamadır. B55'in karşılaştırılabilirlik ilkesi burada schedule kimliğiyle sınırlanamaz. Kapsam, login, scan profili ve uygulama sürümü birlikte değerlendirilir.

URL'den alınan API tanımı da B80'deki gibi güncellenebilir. Aynı takvim ve aynı site adı, iki koşunun aynı endpoint kümesini kullandığını garanti etmez. Bir trend grafiğindeki çizgi değişimi yorumlanmadan önce iki koşunun hangi işleri gerçekten yapabildiği kontrol edilir. Bu ders gerçek trend üretmez; raporu hangi sorularla okumak gerektiğini öğretir.

## Silme ve geçmişin anlamı ayrı sorulardır

Kaynak schedule silmek için ilgili kaydın silme eylemini ve onayı tarif eder. [Silme](https://portswigger.net/burp/documentation/dast/user-guide/working-with-scans/manage-scheduled-scans#deleting-scheduled-scans). Buradan bütün eski sonuçların silindiği veya o anda çalışan işin otomatik iptal edildiği sonucu çıkarılmaz; sayfa bu iki garantiyi vermiyor.

Kendi kontrol defterimiz gelecekteki tekrar niyetini, mevcut koşunun durumunu ve saklanmış artifact'ları ayrı satırlarda tutar. Takvim kaydının kaybolması bütün sistem durumunu tek seferde açıklamaz. Gerçek kullanıcı verisi üzerinde bunu deneyerek öğrenmek yerine yetkili, ayrı bir fixture ve ürünün ilgili işlem belgeleri gerekir. Bu çalışmada yalnız belge incelemesi yapıldı.

## Sonuç raporuna koşu kimliğini ekle

Özgün rapor taslağı schedule kimliği, planlanan zaman, gerçek koşu kimliği, etkin yapılandırma ve gözlenen sonuçla kurulur. Bu tablo üründe birebir aynı alan adları bulunduğu iddiası değildir; kanıt ilişkilerini görünür kılmak içindir. Bir koşu eksik auth nedeniyle kısıtlı kaldıysa onu tamamlanmış geniş kapsamlı değerlendirmeyle aynı çizgi üzerinde açıklamasız birleştirmeyiz.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Next run cuma gösteriyor. Cuma için yetkili ve tamamlanmış test kanıtı mı? Hayır; plan, yetki ve gerçekleşen koşu farklı kayıtlardır.
2. Aynı schedule altında daha çok issue çıktı. Kesin uygulama gerilemesi mi? Kapsam, tanım ve login değişimi de açıklayabilir; karşılaştırma koşullarını incele.
3. Schedule silindi. Geçmiş artifact ve çalışan scan hakkında ne söylenir? Bu sayfadan kesin sonuç çıkmaz; ilgili durumlar ayrıca doğrulanmalıdır. Silme düğmesi bütün yaşam döngüsünün tek kanıtı değildir.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Managing scheduled scans](https://portswigger.net/burp/documentation/dast/user-guide/working-with-scans/manage-scheduled-scans)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/working-with-scans/manage-scheduled-scans)
