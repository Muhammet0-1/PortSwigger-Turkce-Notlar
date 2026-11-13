---
id: ps-b95
title: ServiceNow ticket görünümünde eski değer kısmi başarı ve silme sınırı
tur: ders
seviye: orta
on_kosullar:
- B94
- B55
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/raising-and-managing-tickets
- https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/connecting-servicenow
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B94](ps-b94.md), [B55](ps-b55.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# ServiceNow ticket görünümünde eski değer kısmi başarı ve silme sınırı

## Hedef ve ön koşul

[B94 - ServiceNow trigger eşleşmesinde idempotency ve bekleyen işlem](ps-b94.md) ve [B55 - DAST yeniden test ve trendlerde kaybolan bulgunun anlamı](ps-b55.md) sonrasında link, iş kaydı, görüntülenen durum ve scanner triage sonucunu ayrı okuyabil. Kaynak Cloud/Self-hosted için incelendi; ticket açma, linkleme, work note veya silme işlemi yapılmadı. Özgün olay örnekleri mevcut bir kuruluşun verisi değildir.

## Scan anı ile yaşayan issue kaydı farklıdır

ServiceNow işlemi güncel issue kaydı veya tablo satırı üzerinden açılır; scan içindeki issue sayfası tarihsel görünümü ayırır. Manual formdaki geçici değerler yalnız o ticket'a aittir; action değişince temizlenir. [Manual akış](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/raising-and-managing-tickets#raising-a-ticket-from-an-issue).

Özgün çizgide sabah scan'i I9'u bulsun, öğleden sonra inceleme yeni açıklama eklesin. Sabah ekranından okunan ayrıntıyla öğleden sonraki yaşayan kayıt eşit olmak zorunda değildir. Bir ticket'ın hangi gözlem ve hangi güncel karar üzerinden yaratıldığı kaydedilmelidir. Bu nedenle “aynı issue” ifadesi tek başına tarihsel kanıtın değişmediğini söylemez.

Formda bir değer değiştirmek action'ın ortak varsayılanını değiştirmez. Öğrenme örneğinde tek olay için farklı alıcı gerekebilir; bu geçici seçim bütün gelecek kayıtların rotası olarak kaydedilmemelidir. Geçici değer, saklanan action ve bağlantı default'u üç farklı katmandır.

## Tekrar denemek yeni işlem başlatmakla aynı değildir

Manual tekrar uyarısı yeni kayıt açmayı engellemez. Timeout sonrası Try again/Check again aynı isteği yeniden kullanır ve o işlem için duplicate üretmez. [Başarısız açma](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/raising-and-managing-tickets#duplicate-and-failed-raises).

Özgün zaman çizgisinde dış kayıt oluşmuş fakat yanıt ulaşmamış olsun. “Cevap yok” bilgisini “yazma olmadı” olarak çevirmek belirsizliği gizler. İşlem kimliği korunarak durumunu sorgulamak ile yeni formdan yeni işlem başlatmak aynı karar değildir. Bu ayrım PF11'deki idempotency bilgisini gerçek bir ürün sözleşmesine bağlar.

Bu davranış bütün manual kayıtların tekil olacağını söylemez; kaynak yeni duplicate için uyarıya rağmen devam edilebildiğini de açıklıyor. Retry'nin koruduğu işlem sınırı ile kullanıcının bilinçli yeni oluşturma eylemi ayrı kalır. Burada bu sınır yalnız belgeden okundu, dış sistemde ölçülmedi.

## Link ve work note ayrı sonuç verebilir

Mevcut ticket'a link ve unlink dış kayda work note eklemeyi de dener. Note yazılamasa bile ilişki değişikliği korunabilir; unlink ticket'ı silmez. [Link](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/raising-and-managing-tickets#linking-an-existing-ticket), [unlink](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/raising-and-managing-tickets#unlinking-a-ticket).

Özgün modelde iki bitlik sonuç tut: ilişki kuruldu mu, açıklayıcı not yazıldı mı? “Hata var” diye ikisini de başarısız saymak aynı bağı tekrar kurmaya yöneltebilir. “Link var” diye notun da karşı tarafa ulaştığını varsaymak ise denetlenebilir açıklamayı eksik bırakır. Kısmi başarıyı yazmak sistemi daha anlaşılır kılar; bütün işlemi tek doğru/yanlış değere zorlamaz.

## Ekrandaki değer son başarılı okumadan kalmış olabilir

Beş dakikadan eski ticket bilgisi açılışta yenilenir; başarısız/yavaş yanıtta eski değer gösterilebilir. Yenileme issue triage durumunu değiştirmez. Deleted işareti de linki ve son bilinen bilgileri korur. [Görünüm](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/raising-and-managing-tickets#viewing-linked-tickets).

Özgün örnekte dış iş kapalı, DAST kartında hâlâ açık görünsün. Bu tek görüntü iki sistemin iş kurallarının çeliştiğini kanıtlamaz; son başarılı okuma zamanı bilinmelidir. Tersinde kart kapalı görünse bile uygulamanın düzeltildiği sonucu çıkmaz. Dış iş durumu ve B55'teki teknik yeniden test farklı kanıtlardır.

Çizelgede dış kaydın gerçek durumu, son okunma zamanı ve görünen değer ayrı sütunlar olsun. Görünümün yeniliği, değerin doğruluğundan farklı bir niteliktir. Ürün arayüzündeki renk veya simge tek başına ölçüm zamanı yerine kullanılamaz.

## İlişkiyi kaldırmak ile kayıt kümesini silmek ayrıdır

Tek scan silmede dış link uyarısı engelleyici değildir; toplu silme linked scan'leri varsayılan atlar. Connection silme DAST'taki action/trigger/link/hata kayıtlarını da kaldırır; timeline olayları kalır. [Scan silme](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/raising-and-managing-tickets#deleting-scans-with-linked-tickets), [connection ömrü](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/connecting-servicenow#checking-and-managing-connections).

Özgün ilişki grafiğinde scan, yaşayan issue, connection ve dış ticket ayrı düğümlerdir. Birini kaldırmanın diğerlerini aynı şekilde etkilediğini varsayma. Özellikle dış kaydın silindiği veya teknik kusurun kapandığı iddiası için kaynakta olmayan bir sonuç eklenmez. Bu not silme yönergesi uygulamaz; işlem öncesinde hangi kanıt ilişkisinin kaybolacağını anlayabilmeyi öğretir.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Link kuruldu, work note başarısız. Bütün işlem başarısız mı? Hayır; iki etki ayrı sonuçlanabilir. İlişki ve not durumunu ayrı yaz.
2. Dış ticket kapandı. DAST triage otomatik düzelmiş mi? Yenileme bunu yapmaz; teknik doğrulama ayrı kalır.
3. Timeout olayını üç adımlı çiz. Yazma gerçekleşmiş olabilir, yanıt bilinmiyor, aynı işlem yeniden kontrol edilir. Yeni bir işleme dönüştürmenin neden farklı olduğunu belirt.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Raising and managing tickets](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/raising-and-managing-tickets)
- [Connecting Burp Suite DAST to ServiceNow](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/connecting-servicenow)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/raising-and-managing-tickets)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/integrating-servicenow/connecting-servicenow)
