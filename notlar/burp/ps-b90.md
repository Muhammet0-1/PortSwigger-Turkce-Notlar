---
id: ps-b90
title: DAST ticket ilişkilerinde kanıt erişimi gruplama ve unlink anlamı
tur: ders
seviye: orta
on_kosullar:
- B89
- B56
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/raising-tickets/raising-jira-tickets-manually
- https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/raising-tickets/gitlab-issues
- https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/raising-tickets/trello-cards
- https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/raising-tickets/raise-tickets-multiple
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B89](ps-b89.md), [B56](ps-b56.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST ticket ilişkilerinde kanıt erişimi gruplama ve unlink anlamı

## Hedef ve ön koşul

[B89 - DAST otomatik Jira kurallarında eşleşme zamanı ve tekrar sınırı](ps-b89.md) ve [B56 - DAST rapor dışa aktarımında seçim kimliği ve kanıt kaybı](ps-b56.md) sonrasında dış iş kaydını scanner issue'sundan ve ham teknik kanıttan ayır. Jira/GitLab/Trello manual sonuç akışları için Cloud/Self-hosted belgeleri okundu. Ticket, issue veya kart yaratılmadı; hiçbir üçüncü kişiye sonuç gönderilmedi.

## Oluşturmak ile mevcut kayda bağlamak aynı eylem değildir

Jira'da yeni kayıt bir kural üzerinden açılır; mevcut Jira numarasına link de eklenebilir. GitLab akışında proje ve issue numarası, Trello'da mevcut kartın kısa URL'si kullanılır. [Jira](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/raising-tickets/raising-jira-tickets-manually), [GitLab](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/raising-tickets/gitlab-issues), [Trello](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/raising-tickets/trello-cards).

Özgün örnekte bir düzeltme işi zaten KUT-17 olarak açık olsun. Yeni bir scanner konumunu o işe bağlamak, aynı işi ikinci kez yaratmaktan farklıdır. İlişki doğru kök neden varsayımına dayanmalıdır: aynı başlık, iki kaydın aynı düzeltmeyle kapanacağını kanıtlamaz. Link eklemek teknik benzerliği etiketler; yeniden testin yerine geçmez.

Platform numaralarını tek bir global ID gibi saklamak da belirsiz olur. GitLab'daki proje/issue ilişkisiyle Jira ticket anahtarını veya Trello URL'sini aynı yalın sayı alanına sıkıştırma. Özgün defterimiz platform, proje/board bağlamı, dış kayıt kimliği ve DAST issue kimliğini ayrı tutar. Bu defter ürün içe aktarma formatı değildir; ilişkiyi okuyabilmek için tasarlanmıştır.

## Link kanıta erişim vermek zorunda değildir

Jira ticket'ı issue ayrıntıları ve DAST bağlantısı taşır; HTTP istek/yanıtları otomatik eklenmez. Kaynak, DAST hesabı olmayan geliştirici için HTML raporunun ayrıca eklenmesini bir seçenek olarak anlatır. [Kanıt sınırı](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/raising-tickets/raising-jira-tickets-manually).

Özgün senaryoda geliştirici ticket'ı açıyor ama bağlantıdaki DAST kaydını göremiyor olsun. Buradan “bulgu yeniden üretilemiyor” sonucu çıkarılamaz; henüz kanıtın erişilebilirliği sorunu çözülmemiştir. Tersine uzun bir açıklama bulunması ham yanıtın veya doğru rolün kaydedildiğini göstermez. Alıcının ihtiyacı için teknik bağlam, kapsam, sentetik veya gizlenmiş örnek ve gözlem sınırı seçilir.

B56 rapor filtresini ve kanıt kaybını açıklamıştı. Burada yeni soru alıcının gerçekte hangi materyale ulaşabildiğidir. DAST linki, rapor kopyası ve ticket metni üç farklı nesnedir; güncelleme veya erişim ömürleri aynı olmak zorunda değildir. Bu ders belirli otomatik iki yönlü senkronizasyon varsaymaz.

## Gruplama sayımın birimini değiştirir

Toplu oluşturma her issue için veya aynı issue türü başına kayıt açabilir. Mevcut ticket'a bağlama farklı türleri bir arada tutabilir. Linked tickets görünümü bağlı issue'ları ve ticket durum/önceliğini gösterir. [Toplu işlemler](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/raising-tickets/raise-tickets-multiple).

Özgün küçük model:

| DAST kaydı | Tür | Konum | İş kaydı tercihi |
|---|---|---|---|
| I1 | A | Sayfa-1 | İşi ayrı takip et |
| I2 | A | Sayfa-2 | Aynı düzeltmeye bağlanabilir |
| I3 | B | Sayfa-3 | Ayrı teknik gerekçe gerekir |

Tür başına gruplama seçilirse I1/I2 tek işte toplanabilir. Ancak tür ortaklığı aynı kök nedenin kanıtı değildir: iki ayrı kod yolu aynı scanner sınıfını üretebilir. Bir iş kapatılırken iki konumun da sonucu ayrıca gerekir. Aksi halde daha az ticket sayısı daha az açık konum varmış gibi yorumlanır.

Bu örneğin tersinde tek düzeltme farklı türlerdeki belirtileri çözebilir. Mevcut kayda bağlama böyle bir iş organizasyonuna izin verse bile teknik ilişki gerekçesi yazılmalıdır. Yönlendirme ve sayım modeli, güvenlik sonucunun kendisinden ayrı kayıtlar olarak tutulur.

## Unlink silme veya düzeltme değildir

Jira bağlantısını kaldırmak dış ticket'ı silmez; dış iş ayrıca yönetilir. [Unlink](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/raising-tickets/raising-jira-tickets-manually#unlink-jira-tickets). Bir bağın kaldırılması DAST issue'sunu yeniden test etmez veya uygulamanın düzelmesini sağlamaz.

Özgün I2 yanlış işe bağlandıysa ilişki düzeltilir; teknik gözlem korunur. Öğrenme çiziminde I1/I2 düğümleri ile KUT-17 düğümü arasında oklar çiz. Unlink yalnız ilgili oku kaldırır. Düğümün silinmesi, işin kapanması ve scanner'ın düzeltmeyi doğrulaması başka geçişlerdir. Bu grafik, kullanıcı arayüzündeki düğmenin adından fazla etki çıkarmamayı öğretir.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Jira kaydı oluştu. Ham HTTP kanıtı otomatik olarak içinde mi? Belge bunun otomatik eklenmediğini söyler; alıcının eriştiği materyali ayrıca değerlendir.
2. İki konum tek ticket'ta. Ticket kapanınca ikisi de doğrulanmış düzelme mi? Hayır; iş durumu ve her konumun yeniden test kanıtı ayrı.
3. I2→KUT-17 okunu unlink ile kaldır. Hangi düğüm silinir? Bu modelde hiçbiri. İlişki yönetimi ile veri/kusur yaşam döngüsü aynı değildir.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Raising Jira tickets manually](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/raising-tickets/raising-jira-tickets-manually)
- [Raising GitLab issues from within Burp Suite DAST](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/raising-tickets/gitlab-issues)
- [Raising Trello cards from within Burp Suite DAST](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/raising-tickets/trello-cards)
- [Raising tickets for multiple issues](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/raising-tickets/raise-tickets-multiple)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/raising-tickets/raising-jira-tickets-manually)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/raising-tickets/gitlab-issues)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/raising-tickets/trello-cards)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/work-with-scan-results/raising-tickets/raise-tickets-multiple)
