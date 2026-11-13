---
id: ps-b94
title: ServiceNow trigger eşleşmesinde idempotency ve bekleyen işlem
tur: ders
seviye: orta
on_kosullar:
- B93
- B89
- PF11
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/raising-tickets-automatically
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B93](ps-b93.md), [B89](ps-b89.md), [PF11](../temeller/ps-pf11.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# ServiceNow trigger eşleşmesinde idempotency ve bekleyen işlem

## Hedef ve ön koşul

[B93 - ServiceNow action şemasında zorunlu alan ve mapping kopyası](ps-b93.md), [B89 - DAST otomatik Jira kurallarında eşleşme zamanı ve tekrar sınırı](ps-b89.md) ve [PF11 - Eşzamanlılık Atomiklik ve İşlem Durumunu Modellemek](../temeller/ps-pf11.md) sonrasında otomatik dış yazmanın koşulunu, tekrar birimini ve hata sonrası durumunu ayrı modelle. Cloud/Self-hosted dokümanı kullanıldı; hiçbir trigger veya dış ticket oluşturulmadı. Aşağıdaki durum tablosu özgün öğretim modelidir, ürün iç veri tabanı şeması değildir.

## Trigger actionın ne zaman çalışacağını söyler

Trigger seçili severity, confidence ve site/klasör koşullarını action'a bağlar; yeni trigger tüm seviyeler seçili başlar. False positive ve superseded issue'lar otomatik kayıt açmaz. Değiştirilmiş issue değerleri eşleşmede kullanılır. [Trigger ve eşleşme](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/raising-tickets-automatically#issues-that-get-a-ticket).

Özgün örnekte I8 bugün düşük etki, yarın insan incelemesiyle yüksek etki olarak kaydedilsin. Görünen sınıfın değişmesi geçmişteki bütün işlemlerin yeniden yürütüldüğü anlamına gelmez. Koşulun değeri ile değerlendirildiği olay/zaman ayrı tutulmalıdır. Böylece “artık eşleşiyor ama eski kayıt yok” gözlemi doğrudan teslim arızası ilan edilmez.

Klasör seçiminin altındaki site kümesiyle tek siteyi seçmek de aynı kapsam ifadesi değildir. Eğitim defterinde hem görünen seçim hem kapsanan iş alanı yazılır. DAST operatörünün göremediği sitelerle ilgili ayarların yönetimi ayrı yetki koşuludur; koşul ekranını bütün kurum envanteri sanmayız.

## Aynı issue için hangi kayıt tekrar sayılır

Otomatik dedup birimi issue+connection+table'dır. DAST'tan elle/otomatik yaratılmış kayıt sayılır; yalnız mevcut ticket'a link sayılmaz. Aynı destination'da çakışan action'lardan önce oluşturulanı seçilir; başka tablo veya bağlantı ayrı kayıt üretebilir. [Dedup](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/raising-tickets-automatically#avoiding-duplicate-tickets).

Özgün tablo, uygulama kararını daha açık gösterir:

| I8 için ilişki | Öğretim modelinde sorulacak soru |
|---|---|
| Bağlantı-A / Tablo-X / DAST yaratmış | Mevcut oluşturma kaydı bulundu mu? |
| Bağlantı-A / Tablo-X / yalnız link | İlişki ile oluşturma kökeni ayrıldı mı? |
| Bağlantı-A / Tablo-Y | Hedef tablo kimliği değişti mi? |
| Bağlantı-B / Tablo-X | Bağlantı kimliği değişti mi? |

Aynı görünen ticket başlığı bu anahtarların yerine geçmez. İki ekip ayrı hedef tablolarda çalışıyorsa iki kayıt beklenen iş tasarımı olabilir. Tek kayda zorla indirgemek doğru aktarımın bir kısmını kaybettirebilir. Tersine aynı destination'da tekrar üretim gerçekten varsa önce hangi kimliğin değiştiği incelenir.

Bu açık ServiceNow kuralı B89'daki Jira proje sınırının aynısı değildir. Platformlar arasında etiket benzerliği mekanizma eşitliği sağlamaz. Kaynak ServiceNow için restart ve kayıp yanıt sonrası mevcut kaydı bulma davranışını da tanımlar; bunu bütün dış sistemlerde veya bütün işlem türlerinde genel exactly-once garantisi diye sunmuyoruz.

## Geçmişi işlemek ayrı ve geçici bir seçimdir

Geçmiş sonuç seçeneği her açılışta sıfırlanır; kaydedilen trigger için son başarılı scan'leri arka planda işler. [Geçmiş sonuçlar](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/raising-tickets-automatically#raising-tickets-for-issues-you-already-have).

Özgün zaman çizgisinde T1 geçmiş sonuçlarla kaydedilsin, sonra T2 normal kaydedilsin. T1'in seçimi T2'ye taşınmış varsayılmaz. Bir site için bugünkü scan yoksa geçmiş başarılı scan'den gelen ticket daha eski kanıt taşıyabilir. Dış kayıt tarihiyle teknik gözlemin tarihi aynı sütuna yazılmaz.

Arka plan işinin bitmemiş olması ile hiç planlanmamış olması farklıdır. Eğitim durumları bekleniyor, oluşturuldu, geçici hata, kalıcı ret olabilir. Bunlar ürünün birebir status enum'u olarak değil olayları sınıflandırmak için kullanılır. Her durumdan sonraki meşru adım aynı değildir.

## Hata sınıfı tekrar davranışını değiştirir

ServiceNow'un ticket'ı reddetmesi arka plan retry'sine girmez; daha sonraki scan ayrı fırsattır. Diğer hatalarda gecikmeli retry, rate limitte belirtilen bekleme uygulanır. Connection kaydı bekleyenleri hemen yeniden dener; hata sayımı 30 günle sınırlıdır. [Başarısız üretim](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/raising-tickets-automatically#when-a-ticket-isn-t-raised).

Özgün örnekte zorunlu alan eksikliği için sadece beklemek, hiç değiştirilmemiş girdiyi iyileştirmez. Geçici ağ kesintisinde ise her seferinde yeni action açmak gereksiz kimlik karmaşası yaratabilir. Hata kategorisi, bekleyen işlem kimliği ve düzeltmenin hangi girdiyi değiştirdiği beraber kaydedilir. Sayaçtan düşmüş bir hata, otomatik olarak başarılı ticket kanıtı değildir; sayacın ömrü ile işin ömrü ayrıdır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Var olan ticket sadece linklendi. Otomatik dedup kesin yeni kayıt açmayı engeller mi? Kaynak bu kökeni DAST'tan oluşturulan kayıtla aynı saymaz.
2. Hata sayacı zamanla azaldı. Başarı kanıtı mı? Hayır; zaman penceresi veya başka durum geçişi olabilir. Oluşan kayıt ayrı görülmeli.
3. I8 için iki bağlantı/tek tablo çiz. Aynı issue adıyla tek global anahtar yazmak neden yetersiz? Connection kimliği de kararın parçasıdır; iki hedefi yanlış birleştirir.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Raising tickets automatically](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/raising-tickets-automatically)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/raising-tickets-automatically)
