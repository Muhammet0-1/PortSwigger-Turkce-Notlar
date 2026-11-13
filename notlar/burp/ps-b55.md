---
id: ps-b55
title: DAST yeniden test ve trendlerde kaybolan bulgunun anlamı
tur: ders
seviye: orta
on_kosullar:
- B54
- B50
- B27
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/retest-issues
- https://portswigger.net/burp/documentation/dast/user-guide/reference/issue-statuses
- https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/track-issues
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B54](ps-b54.md), [B50](ps-b50.md), [B27](ps-b27.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST yeniden test ve trendlerde kaybolan bulgunun anlamı

## Hedef ve ön koşul

[B54 - DAST issue durumunda insan kararı kural kapsamı ve geri alma](ps-b54.md) ve [B50 - DAST site ağacında ayar mirası ve etkin yapılandırma](ps-b50.md) sonrasında bir issue'nun yeni raporda görünmemesiyle düzeltmenin yeniden test edilmesini ayır. DAST Cloud/self-hosted sonuç yaşam döngüsü anlatılıyor. Re-test, yeni ilgili istekler üretir; bu derste başlatılmadı ve gerçek bir düzeltme onaylanmadı.

## Retest eski kaydı tekrar okumak değildir

DAST re-test ilgili istekleri yeniden yürütür ve sonucu timeline'a kaydeder. Sonraki scan önceki issue konumunu kapsadığında otomatik tekrar test de yapabilir. [Re-test](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/retest-issues). Sonuç sayfasında düğmeye basmak, salt metadata güncellemesi olarak yorumlanmaz; hedefe yeni testtir.

Özgün senaryoda önceki issue özel ayar ekranında bulunmuş, sonraki scan'in login'i başarısız olmuş olsun. Ekrana hiç ulaşılamadıysa o issue'nun yeni listede görünmemesi bir düzeltme kontrolü değildir. Aynı şekilde endpoint scope dışına çıkarılmışsa ölçüm nesnesi değişmiştir. Önce ulaşılabilir konum ve eşdeğer hesap bağlamı doğrulanmalıdır.

## Fixed confirmed için olumlu yeniden test gerekir

Re-test belgesi, yalnız görünmeme durumunun çözüldü sayılmadığını; scanner'ın pozitif olarak tekrar test etmesi gerektiğini açıklar. Issue status referansında belirsiz tekrar test Inconclusive olarak ayrılır. [Otomatik doğrulama](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/retest-issues#automatic-resolution-confirmation), [durumlar](https://portswigger.net/burp/documentation/dast/user-guide/reference/issue-statuses#scanner-statuses). Bu ayrım ağ/auth hatasını güvenlik başarısına dönüştürmez.

Özgün dört satırlı iz:

| Sonraki koşul | Gözlem | Güvenli yorum |
|---|---|---|
| Aynı konum, geçerli oturum | İlgili kontrol olumlu tamamlandı | Scanner düzeltme kanıtı değerlendirilebilir |
| Login başarısız | İşlev yanıtı yok | Düzeltme gösterilmedi |
| Konum scope dışında | Kontrol yok | Kapsam eksik |
| Timeout | Sonuç yok | Belirsizlik |

Tablo ürünün her hata için kesin UI metnini tahmin etmez; kanıt anlamını ayırır. İlk satırda bile bütün uygulamanın güvenli olduğu sonucu çıkmaz, yalnız belirli issue ve koşul ele alınmıştır.

## Trend belgesindeki kısa ifade tek başına yeterli değildir

Trend sayfası Resolved başlığını son scan'de artık görülmeyen issue olarak kısa anlatır. Buna karşılık güncel re-test/status sayfaları açık pozitif test koşulu koyar. [Trend özeti](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/track-issues#viewing-the-dashboard-for-a-site). Bu belge farkını sessizce tek bir geniş kurala çevirmiyoruz: teknik düzeltme iddiasında timeline ve re-test kanıtı esas alınır. Kurulu sürümdeki UI davranışı burada doğrulanmadı.

Özgün grafikte toplam aday sayısı 8'den 3'e düşsün. Beşinin nedeni fix, kapsam daralması, auth kaybı veya triage değişimi olabilir. Tek çizgi bu nedenleri göstermez. Sonuç defterinde her düşüşün ölçüm koşulu ve kanıt türü yer alır; tek başına sayı nedensel açıklama değildir.

## Karşılaştırılabilir scan bir kayıt sözleşmesidir

Uygulama sürümü, scope, login, etkin config, worker erişimi ve issue kuralları birlikte saklanır. New veya Regressed etiketi de aynı kapsam ve ilişkilendirme varsayımlarından bağımsız değildir. Tekrar testin tarihi, tetikleyen kişi ve sonucu timeline'da bulunur; bu iz insanın “düzeltildi” yorumuyla ayrı tutulur.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Sonraki scan'de login başarısız, issue yok. Düzeltme gösterildi mi? Hayır; ilgili konum test edilmemiş olabilir.
2. Trend özetiyle retest referansı farklı kesinlikte. Ne yazılır? Fark belirtilir; doğrulanmış düzeltme için timeline/re-test kanıtı aranır.
3. 8→3 grafiğine her eksilen kayıt için neden ve kanıt sütunu ekle. Kapsam/triage değişimini kod düzeltmesinden ayırmadan iyileşme sayısı çıkarma.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Re-testing issues](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/retest-issues)
- [Issue statuses](https://portswigger.net/burp/documentation/dast/user-guide/reference/issue-statuses)
- [Tracking issues over time](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/track-issues)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/retest-issues)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/reference/issue-statuses)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/track-issues)
