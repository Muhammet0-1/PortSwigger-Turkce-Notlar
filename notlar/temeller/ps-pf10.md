---
id: ps-pf10
title: Hipotez Baseline Kontrol ve Kanıt Tasarlamak
tur: ders
seviye: başlangıç
on_kosullar:
- PF01
- PF02
kaynaklar:
- https://portswigger.net/web-security/essential-skills
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](ps-pf01.md), [PF02](ps-pf02.md)

**Seviye:** başlangıç  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Hipotez Baseline Kontrol ve Kanıt Tasarlamak

**Hedef:** Bir araç çıktısından doğrulanmış güvenlik sonucuna geçerken eksik olan mantıksal adımı bulmak. Ön koşullar PF01 ve PF02. Bu notun kayıt yöntemi kasa için özgün tasarlanmıştır; PortSwigger'dan aktarılmış bir rapor şablonu değildir.

## Bilinmeyen problemi araştırmak

Academy, aynı kök nedenin tek lab örneğinden daha fazla görünümü olduğunu vurgular. Mystery yaklaşımı açık türünü önceden bilmeden uygulamayı anlamayı çalıştırır. Scanner'ın manuel çalışmaya katkısı ise insanın hipotez ve sonuç değerlendirmesinin yanında düşünülür. [Essential skills](https://portswigger.net/web-security/essential-skills) bu öğrenme gerekçesinin kaynağıdır; burada sunulan aşağıdaki deney tasarımı özgün bir öğretim aracıdır.

Bir güvenlik iddiasını şu cümleyle başlat: “Şu koşullarda, şu aktörün şu nesnede yapmaması gereken şu etki gerçekleşiyor.” Yalnız “yanıt farklı” ifadesi güvenlik kuralını tanımlamaz. İlk adım her zaman kendi sistemin veya açıkça izin verilen eğitim ortamının sınırını belirlemektir. Bu not herhangi bir üçüncü taraf hedefinde deneme yetkisi sağlamaz.

## Kendi sentetik deneyimiz

Bir ders uygulamasında Ece'nin kendisine ait taslak başlığını değiştirmesine izin verildiğini, Can'ın taslağını değiştirmesine izin verilmediğini varsayalım. Kural sahibi bunu açıkça belirlemiştir. Hipotez: “Servis, oturumu doğruluyor fakat nesne sahibini kontrol etmiyor.”

| Deneme | Aktör | Nesne | Beklenti | Ölçülen alan |
|---|---|---|---|---|
| B0 baseline | Ece | Ece taslağı | Başlık değişebilir | Önce/sonra title |
| N0 negatif kontrol | Anonim | Ece taslağı | Değişemez | Önce/sonra title |
| H1 hipotez | Ece | Can taslağı | Değişemez | Önce/sonra title |
| P0 pozitif gözlem kontrolü | Can | Can taslağı | Başlık değişebilir | Aynı okuma yolunun sonucu |
| R0 tekrar | Ece | Can taslağı | Değişemez | Temiz fixture sonrası sonuç |

Bu tablo bir deney planıdır, çalıştırılmış sonuç değildir. B0 ve P0, nesne okuma/yazma yolunun doğru çalıştığını kontrol eder. N0, tamamen oturumsuz yolun davranışını gösterir; tek başına yatay yetkiyi ispatlamaz. H1'de beklenmeyen değişim görülürse önce hangi oturumun gerçekten gönderildiğine ve nesnenin kime ait olduğuna dönülür.

## Baseline neden yeniden alınır

Başlangıç ölçümünün görevi normal davranışa bir referans sağlamaktır. Son başarılı yanıtın ekran görüntüsü yetmez: uygulama sürümü, fixture kimliği, hesap, nesne durumu ve tarih kaydedilir. Bu eğitimde token yerine `FAKE_ECE` gibi sabit işaretler kullanılabilir. Gerçek ortamda sırları rapora taşımadan yerel korumalı kanıt referansı kullanılır.

Önce ve sonra karşılaştırması değiştirilemeyen gözlem alanıyla yapılmalıdır. Liste sayfası cache'den geliyor olabilir; edit yanıtı yalnız kuyruğa kabulü gösterebilir. Uygulamanın otoritatif durumunu doğrulayan bağımsız okuma veya yerel testte doğrudan durum assert'i eklenir. Okuma da aynı hatalı cache katmanına bakıyorsa iki ekran görüntüsü bağımsız kanıt sayılmaz.

## Tek değişken ilkesi ve etkileşimler

Başlangıçta bir boyutu değiştir: hesap, nesne, yöntem, içerik türü, veri alanı veya akış sırası. Buna rağmen bazı hatalar iki koşulun birlikte olmasına bağlıdır. Bu durumda “tek değişkenli deneme yetmedi” sonucunu kaydet; sonra küçük bir kombinasyon matrisi kur. Rastgele onlarca alanı aynı anda değiştirmek, olası etkiyi hangi koşulun ürettiğini gizler.

Encoding karşılaştırmasında ham baytlar ile arayüzün çözdüğü gösterimi ayrı sakla. Örneğin `%2541` ve `A` aynı son harfe dönüşebilse de dönüşüm sayıları farklıdır. AP01'in yerel deneyi bu temsil ayrımını ölçer; herhangi bir güvenlik açığını kendi başına kanıtlamaz.

## Alternatif açıklamaları ele

Yanıt uzunluğunun değişmesi; zaman damgası, rastgele istek kimliği, farklı dil, sıkıştırma veya giriş yönlendirmesinden kaynaklanabilir. Gecikme; soğuk bağlantı, kuyruk, DNS/TLS kurulumu veya istemci yükü olabilir. Birden fazla sentetik kontrol aynı gecikmeyi gösteriyorsa hipotezle özel ilişki zayıftır. Zaman farkı için örnek sayısı, ortam ve değişkenlik verilmeden kesin eşik uydurma.

OAST etkileşimi gibi dış gözlem, ancak doğru denemeye bağlandığında anlam kazanır. Bir DNS sorgusu ağdaki bir bileşenin ismi çözdüğünü gösterebilir; otomatik olarak sunucunun korumalı veriyi okuduğunu veya kod çalıştırdığını göstermez. Burada OAST trafiği üretilmemiştir; ilgili araç dersindeki kanıt sınırlarına hazırlık yapılır.

## Kanıt kaydının asgari alanları

~~~text
case_id: LOCAL-EXAMPLE-01
claim: Ece, Can'ın taslak başlığını değiştirememeli
environment: bu ders için tanımlanan sentetik model
baseline: henüz çalıştırılmadı
controlled_change: yalnız object_id
observation: henüz yok
alternative_explanations: oturum değişmesi; cache; yanlış sahiplik
conclusion: açık; doğrulanmış bulgu yok
next_check: yerel fixture üzerinde önce-sonra durum assert'i
~~~

Kayıt, boşluğu gizlemek için beklenen sonucu gerçek gözlem diye doldurmaz. “Kaynakta anlatılıyor”, “kodda riskli yol görüldü”, “fixture ile yeniden üretildi” ve “gerçek labda gözlendi” ayrı kanıt düzeyleridir. Kullanıcının öğrenme durumu bunlardan bağımsızdır.

## Düzeltmeden sonra aynı iddiayı sınamak

Regresyon denemesi H1'i reddetmeli ve B0/P0 izinli yollarını korumalıdır. Düzeltme yalnız nesne kimliğinin biçimini değiştirdiyse, sahiplik kuralının sunucuda uygulanıp uygulanmadığı hâlâ sorulur. İkinci temsil, eski API sürümü ve alternatif eylem aynı politika girişine ulaşıyor mu incelenir. Bu öneriler eğitim modelinin test tasarımıdır; gerçek hedef üzerinde otomatik yürütülen tarama değildir.

## Alıştırmalar

1. H1 için 403 dönüyor fakat fixture title değişmiş. Sonuç nedir?
2. H1 200 döndü, body login formu, durum değişmedi. Yetki açığı ispatlandı mı?
3. Bir scanner “high” dedi. Hangi eksik alanları doldurmalısın?
4. Negatif kontrol değişmedi ama pozitif kontrol de değişmiyor. Deney yorumlanabilir mi?

> **Success:** Açıklamalı çözümler
> 1. Yanıt ret bildirse de iş kuralı ihlal edilmiştir; başarısız yanıtın yan etkileri ayrıca test edilmelidir.
> 2. Hayır; istenen güvenlik etkisi gözlenmedi. Oturum ve yönlendirme incelenir.
> 3. Kesin girdi/koşul, baseline, kontrol, son durum, alternatif açıklamalar, tekrar ve etki sınırı. Araç etiketi bu alanları doldurmaz.
> 4. Gözlem veya yazma yolu çalışmıyor olabilir. Pozitif kontrol düzelmeden H1'in başarısızlığı güvenlik kanıtı sayılmaz.

Bu ders, her labın spoiler içermeyen keşif bölümünün ortak ön koşuludur. Lab kimliğini veya başlığını bilmek hipotezi daraltır; mystery alıştırmalarında başlığı gizlemek öğrenme amacıyla yapılır.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/essential-skills)
