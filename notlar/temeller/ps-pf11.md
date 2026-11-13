---
id: ps-pf11
title: Eşzamanlılık Atomiklik ve İşlem Durumunu Modellemek
tur: ders
seviye: başlangıç
on_kosullar:
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/race-conditions
- https://docs.python.org/3.14/library/threading.html
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF03](ps-pf03.md), [PF10](ps-pf10.md)

**Seviye:** başlangıç  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Eşzamanlılık Atomiklik ve İşlem Durumunu Modellemek

**Hedef:** Bir işlemin sırayla doğru fakat iç içe yürütüldüğünde yanlış olabileceğini açıklamak; kilit, transaction ve idempotency'nin farklı sözleşmelerini ayırmak. Ön koşullar PF03 ve PF10. Genel bağlam: Race Condition (bu derleme dışında).

## İşlemi adımlara ayır

PortSwigger, paylaşılan durumdaki eşzamanlı etkileşimleri ve tek isteğin içindeki geçici durumları incelemeyi öğretir. Kontrol ile güncellemenin ayrılması limit aşımına yol açabilir. Savunma bölümünde hassas durum değişikliklerinin veri deposu düzeyinde atomik yapılması ve bütünlük kısıtlarının kullanılması önerilir. Oturum kilidi, farklı veri deposundaki iş kuralını kendiliğinden korumaz. Kaynak: [Race conditions](https://portswigger.net/web-security/race-conditions#how-to-prevent-race-condition-vulnerabilities). Aşağıdaki atölye koltuğu örneği bu kasa için özgün tasarımdır; kaynağın lab çözümü değildir.

Yerel atölyede tek koltuk kaldığını varsayalım. A ve B adlı iki sentetik başvuru şu üç adımı yapıyor: kalan sayıyı oku, pozitifse başvuruyu kabul et, kalan sayıyı güncelle. Politika `accepted <= capacity` ve `remaining + accepted == capacity` olmak üzere iki invariant içerir.

| Adım | A | B | Ortak durum |
|---|---|---|---|
| 1 | remaining=1 okur | — | remaining=1 |
| 2 | — | remaining=1 okur | remaining=1 |
| 3 | kabul eder, 0 yazar | — | accepted=1 |
| 4 | — | eski okuma ile kabul eder, 0 yazar | accepted=2 |

Son sayaç sıfırdır, negatif değildir; buna rağmen iki kişi kabul edildiği için kapasite aşılmıştır. Yalnız “remaining negatif mi” testi bu hatayı kaçırır. Kök neden, doğru kararın hangi durum sürümüne dayandığının kaybolmasıdır.

## Eşzamanlı ve paralel farklıdır

İki işlem aynı zaman aralığında ilerleyebilir; CPU'da aynı anda yürümeleri zorunlu değildir. Birinci işlem veri okuduktan sonra ikinciye sıra verilmesi yeterlidir. Bu nedenle tek çekirdek, GIL veya düşük trafik birden fazla adımdan oluşan iş kuralını otomatik atomik yapmaz. Python'un [threading belgesi](https://docs.python.org/3.14/library/threading.html#gil-and-performance-considerations) çalışma modelini açıklar; bu not bütün Python uygulamalarının aynı runtime yapılandırmasına sahip olduğunu varsaymaz.

Test tasarımında rastgele uyku ekleyip yarışın tesadüfen oluşmasını beklemek yerine adımları görünür hale getir. A'nın okuması, B'nin okuması, A'nın yazması, B'nin yazması sırası sabitlenebilir. Bu bir scheduler modelidir; üretim ağında yarış penceresinin süresini ölçmez.

## Kritik bölümün kapsamı

Tek süreçteki örnek düzeltmede aynı kilit altında hem kapasite kontrolü hem kabul kaydı hem sayaç güncellemesi bulunur. Yalnız yazma satırını kilitlemek, iki eski okumanın kararını düzeltmez. Python `Lock` context manager ile edinilip bırakılabilir; bekleyen iş parçacıklarından hangisinin önce ilerleyeceği garanti edilmez. Kaynak: [Lock objects](https://docs.python.org/3.14/library/threading.html#lock-objects).

~~~text
kilidi al
  güncel kapasiteyi kontrol et
  kabul sonucunu ve sayacı birlikte değiştir
kilidi bırak
~~~

Bu şema gerçek uygulama kodu veya çalıştırılmış sonuç değildir. Kilit kapsamına yavaş dış servis çağrısı eklemek bekleme ve başarısızlık davranışını değiştirir. İki ayrı sunucu sürecinde iki ayrı bellek kilidi varsa tek bir ortak kritik bölüm oluşmaz. Verinin otoritesi veritabanıysa o depodaki atomik koşullu yazma, uygun isolation ve kısıtlar tasarlanmalıdır.

## Transaction neyi garanti eder

Transaction birden fazla değişikliği commit/rollback sınırına toplar. Ancak yalnız transaction kullanmak her izolasyon hatasını engellemez: iki işlem aynı eski durumu okuyabilir; seçilen isolation ve sorgu kilitleme davranışı belirleyicidir. Bir kaydın yalnız bir kere oluşturulması gerekiyorsa bu iş kuralını unique constraint ile temsil etmek ek savunma sağlar. Uygulama constraint ihlalini “başarılı” diye gizlememelidir.

Atölye örneğinde kabul tablosuna ekleme ile kapasite azaltma ayrı commit olursa ilk işlemden sonra çöküş birini kalıcı, diğerini eksik bırakabilir. Ağda ikinci servise bildirim de gerekiyorsa veritabanı rollback'i gönderilmiş mesajı geri çağırmaz. Bu, dağıtık iş akışı tasarımının ayrı bir problemidir; bu temel not onun tam çözümünü vaat etmez.

## Idempotency farklı bir soruya cevap verir

Aynı mantıksal istek, yanıt kaybolduğu için yeniden gönderilebilir. İdempotent sözleşme bu tekrarın ikinci bir iş etkisi oluşturmamasını hedefler. Eğitim modelinde anahtar yalnız sabit bir string değil, aktör ve işlem kapsamına bağlıdır. Aynı anahtar aynı içerikle gelirse önceki sonuç dönebilir; farklı içerikle gelirse çelişki açıkça reddedilir.

Buna karşılık A ve B birbirinden farklı başvurulardır. Aynı anahtarı kullanmadıkları için idempotency tek başına toplam kapasiteyi korumaz. Kapasite invariant'ı yine atomik kontrol gerektirir. İdempotency kaydının yaratılması da yarışabilir; onu korumayan tasarım “bir kere” demesine rağmen iki işlem başlatabilir.

## Kontrollü kanıt ve yanlış pozitifler

Baseline'da A tamamlanır, sonra B başlar; bir kabul beklenir. Negatif kontrolde kapasite sıfırdır; hiç kabul beklenmez. Yarış modelinde iki okuma yazmalardan önce yapılır; kabul sayısı ölçülür. Düzeltilmiş sürümde aynı iş yüküyle hem toplam kabul hem kalan sayının tutarlılığı kontrol edilir. Sadece HTTP status sayısı iş etkisinin yerini tutmaz.

Burp Repeater'ın grup gönderimi yetkili lablarda isteklerin zaman ilişkisini incelemeye yardımcı olur. İstemcinin paralel gönderimi sunucuda aynı kritik aralığa girildiğini kanıtlamaz; oturum, kuyruk ve bağlantı davranışı sonucu etkileyebilir. Bu notta Burp üzerinden hiçbir istek gönderilmedi. [AP06](../uygulamalar/ps-ap06.md) bu modeli 14 yerel test ve deterministik adım sıralarıyla uygular; canlı ağ yarışı doğrulandığı anlamına gelmez.

## Savunma ve yeniden test

Önce korunacak invariant'ı yaz. Ardından onun otoritatif verisini belirle ve bütün erişim yollarında aynı karar sınırını kur. Düzeltmeyi yalnız başarısız örnekte değil normal tekil, tekrarlanan ve farklı başvurulu akışlarda sınayarak gözlenebilir sonuçları karşılaştır. Başvurunun kabul edilmiş ama sayacın güncellenmemiş olması gibi kısmi durumlar ayrıca test edilmelidir.

## Alıştırmalar

1. Son remaining=0 iken accepted=2 nasıl mümkündür?
2. Her request için yeni Lock nesnesi yaratmak neden korumaz?
3. Idempotency anahtarı farklı iki kullanıcı aynı son koltuğu alabiliyorsa hangi kural eksiktir?
4. Bir paralel denemede hata oluşmadı; yarış yok denebilir mi?

> **Success:** Açıklamalı cevaplar
> 1. İki karar aynı eski remaining=1 değerini kullanmış, son yazı önceki yazıyı örtmüştür.
> 2. İşlemler aynı kilidi paylaşmadığı için birbirlerini beklemez.
> 3. Ortak kapasite üzerinde atomik koşul ve değişim. Tekrar önleme farklı işlemlerin rekabetini çözmez.
> 4. Hayır. Deneme gerekli iç içe yürütmeyi üretmemiş olabilir. Kod modeli, kontrol edilen scheduler ve iş etkisi ölçümü beraber değerlendirilir.

**Sınır:** Bu ders kavramsal ve açıklama amaçlıdır. HTTP/2 zamanlama tekniklerinin, çok uç noktalı yarışların ve bütün veritabanı isolation seviyelerinin tam öğretimi değildir; kaynak alt başlıkları Academy/Research derslerinde açık tutulur.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/race-conditions)
- [docs.python.org](https://docs.python.org/3.14/library/threading.html)
