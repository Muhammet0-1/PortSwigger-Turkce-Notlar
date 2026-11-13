---
id: ps-b89
title: DAST otomatik Jira kurallarında eşleşme zamanı ve tekrar sınırı
tur: ders
seviye: orta
on_kosullar:
- B88
- B54
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/raising-jira-tickets-automatically
- https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/conditional-field-mapping
- https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/managing-jira-ticket-duplication
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B88](ps-b88.md), [B54](ps-b54.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST otomatik Jira kurallarında eşleşme zamanı ve tekrar sınırı

## Hedef ve ön koşul

[B88 - DAST Jira bağlantısında hesap yetkisi ve ticket şemasını ayırmak](ps-b88.md) ve [B54 - DAST issue durumunda insan kararı kural kapsamı ve geri alma](ps-b54.md) sonrasında otomatik ticket kararını filtre, site, zaman ve proje kimliğiyle açıkla. Cloud/Self-hosted kaynakları okundu; kural kaydedilmedi ve dış sistemde kayıt açılmadı. Aşağıdaki tablolar ürün test sonucu değil, özgün akıl yürütme araçlarıdır.

## Severity ile confidence farklı eksenlerdir

Otomatik Jira kuralı severity/confidence düzeyleri ve hedef siteleri seçer; proje/ticket tipi/custom alanlar ayrıca belirlenir. [Otomatik kurallar](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/raising-jira-tickets-automatically). Teknik etki sınıfı ile scanner'ın kanıt güveni aynı ölçü değildir; bunları tek “önem” puanına indirgemek neden bir kaydın açıldığını gizler.

Özgün modelimiz yalnız iki severity ve iki confidence etiketi kullansın. Bunlar DAST değerlerinin tam listesi değil, mantığı küçük tutan örnektir:

| Kural | Severity kümesi | Confidence kümesi | Eğitim yönlendirmesi |
|---|---|---|---|
| A | Yüksek | Yüksek | Öncelikli inceleme |
| B | Yüksek | Düşük | Kanıt tamamlama |
| C | Düşük | Yüksek | Planlı inceleme |

Burada yüksek confidence düşük severity'yi yüksek etkiye dönüştürmez. Ticket başlığında “öncelikli” yazması da bağımsız doğrulanmış zafiyet anlamına gelmez. Ekip iş sırasını otomatikleştirebilir; teknik doğrulama zinciri bununla kendiliğinden tamamlanmaz.

## Kural kesişmesi koşullu alan seçimini belirsizleştirir

Conditional mapping farklı kombinasyonlara ayrı custom değerler verir; severity/confidence kriterleri çakışırsa DAST bazı kuralların ticket açmasını engelleyebilir. Kaynak hangi çakışan kuralın kazanacağını genel bir öncelik sırası olarak tanımlamaz. [Koşullu eşleme](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/conditional-field-mapping#setting-up-conditional-mapping).

Örneğin B'nin confidence kümesine Yüksek de eklenirse A ve B aynı hücreyi kapsar. A'nın listede önce görünmesini kesin öncelik kuralı sanma. Öğrenme yöntemi her hücre için kaç kural eşleştiğini yazmaktır. Sıfır beklenmeyen bir açık, iki ise çakışma olabilir; ne beklendiği önce ekip modelinde tanımlanır. Böylece “bazı ticket'lar gelmedi” şikâyeti yalnız ağ arızası gibi ele alınmaz.

Kural kopyalamak yeni isim üretir fakat koşulların amacını otomatik değiştirmez. [Duplicate rule](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/raising-jira-tickets-automatically#duplicating-rules-for-automatic-tickets). Kopya için site, seviye ve yönlendirme sütunlarını tekrar okumak gerekir. Kural adının farklılığı iki kümenin ayrık olduğunu göstermez.

## Kaydetmek geçmiş sonuçlara da yazma başlatabilir

Yeni kural normalde sonraki scan ile ticket açar. En son başarılı scan'in eşleşen issue'ları için seçenek etkinleştirilirse süreç Save sırasında başlar. [Önceki sonuçlar](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/raising-jira-tickets-automatically#raising-tickets-for-previously-found-issues).

Özgün zaman çizgisinde sabah scan'i, öğlen yeni kural, akşam planlanan scan bulunsun. Geçmiş sonuç seçimi açıksa ilk ticket'ı akşam beklemek yanlıştır. Bu nedenle ayar kaydı salt yerel form saklama gibi düşünülmez. Ticket yaratılma zamanı ile issue'nun ilk gözlem zamanı farklıdır; gecikmiş yönlendirme, yeni güvenlik olayı olarak etiketlenmemelidir.

## Tekrar engeli evrensel tek kayıt garantisi değildir

Jira dedup sayfası yeni issue'yu mevcut site bağlamında tanımlar. Tekrarlayan/regressed issue için daha önce açılan ticket bağlantısı kullanılabilir. Aynı issue için aynı Jira projesine yönelen otomatik kurallar tek kayıt üretir; farklı projelerde ayrı kayıt oluşabilir. [Tekrar mantığı](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/managing-jira-ticket-duplication).

Özgün örnekte I7, Eğitim ve Platform projelerinde ayrı iş sahiplerine aktarılmış olsun. İki ticket sayısı iki teknik kusur sayısı değildir. Tersine tek ticket'a birçok konum bağlanmışsa bir ticket sayısı bir konum demek değildir. Rapor hangi birimi saydığını belirtmelidir: scanner issue, konum, Jira işi veya iş grubu.

Belge bu mekanizmayı dağıtık işlem, bütün platformlarda exactly-once teslim veya kapanmış Jira kaydını otomatik yeniden açma garantisi diye sunmaz. Kaynağın açıklamadığı kapanma/silme/retry durumlarında sonuç icat etmiyoruz. Kontrol için issue kimliği, site, proje ve linked ticket ilişkisi birlikte tutulur; B90 ilişkiyi elle yönetmeyi açıklar.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. A ve B aynı hücreyi kapsıyor. İlk satır kesin kazanır mı? Kaynak bunu garanti etmez; kesişimi görünür kıl ve ayrık koşul tasarla.
2. Kural öğlen kaydedildi; geçmiş sonuç seçeneği açık. Akşam scan'inden önce ticket olabilir mi? Evet; kaynak Save ile önceki başarılı scan için sürecin başlayabileceğini açıklar.
3. Bir issue iki projeye yönlendirildi. İki kayıt otomatik olarak dedup kusuru mu? Hayır; belge proje sınırını ayırır. Sayımın teknik issue mu iş kaydı mı olduğunu belirt.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Raising Jira tickets automatically](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/raising-jira-tickets-automatically)
- [Conditional field mapping](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/conditional-field-mapping)
- [Managing Jira ticket duplication](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/managing-jira-ticket-duplication)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/raising-jira-tickets-automatically)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/conditional-field-mapping)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/integrate-issue-tracking-platforms/managing-jira-ticket-duplication)
