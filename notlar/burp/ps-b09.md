---
id: ps-b09
title: Logger ile araç trafiği ve kayıt sınırını doğrulamak
tur: ders
seviye: orta
on_kosullar:
- B05
- B06
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/logger
- https://portswigger.net/burp/documentation/desktop/tools/logger/filter
- https://portswigger.net/burp/documentation/desktop/tools/logger/entries
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Community / Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B05](ps-b05.md), [B06](ps-b06.md)

**Seviye:** orta  
**Edition:** Community / Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Logger ile araç trafiği ve kayıt sınırını doğrulamak

## Hedef

[B05 - Proxy interception history ve görünmeyen mesaj](ps-b05.md) ve [B06 - Repeater ile tek değişkenli istek deneyi](ps-b06.md) sonrasında bir isteğin hangi araçtan çıktığını ve neden görünmediğini açıklayabilmek. Logger, Repeater/Scanner/extension ve session handling değişikliklerini gözlemlemek için merkezi bir HTTP görünümü sağlar; Proxy history ise proxylenen browser trafiğine odaklanır. [Logger genel bakışı](https://portswigger.net/burp/documentation/desktop/tools/logger).

## Capture ile view arasındaki geri dönüş farkı

Capture filtresine alınmayan öğe Logger tarafından tutulmaz; sonradan filtreyi kaldırmak geri getirmez. View filtresi ise tutulmuş kaydı saklar ve kaldırıldığında görünür hale getirebilir. [Logger filtreleri](https://portswigger.net/burp/documentation/desktop/tools/logger/filter). Bu ayrım, testin kanıt saklama tasarımının parçasıdır.

Sentetik örnek: A Proxy GET, B Repeater GET, C extension GET. Capture yalnız Repeater ise depoda B vardır. View yalnız 2xx gösterirken B'nin yanıtı 403 ise ekran boştur; view kaldırılınca B gelir, A ve C gelmez. Bu bir küme örneğidir; gerçek Burp çıktısı değildir. Ekranın boş olması “hiç trafik üretilmedi” demek değildir.

## Bir isteği uçtan uca ilişkilendir

İlk deneyde istek sahibini, hedefi ve test sırasını kaydet. Mesaja sentetik `X-Lab-Trace: case-01` eklemek ilişkiyi kolaylaştırabilir; fakat ilave header'ın davranışı değiştirmediğini kontrol et. Sonra Repeater'daki taslak ile Logger'daki gönderimi karşılaştır: session rule Cookie'yi değiştirmiş mi, macro önce istek üretmiş mi, extension yeni mesaj eklemiş mi? Ana istek bir tane olsa bile gerçek işlem birden fazla HTTP mesajından oluşabilir.

Pozitif kontrol, beklediğin tek araç isteğinin görülmesi; negatif kontrol, başka araca ait kayıtların yanlışlıkla aynı hipoteze kanıt sayılmamasıdır. Logger'a görünmeyen bağımsız sistem trafiği konusunda tam ağ gözlemcisi iddiası kurma. Bir extension'ın her dış bağlantısının mutlaka burada temsil edildiğini varsayma; gözlem sınırı Burp'ün kayıt mekanizmasıdır.

## Saklama ve dışa aktarma

Kayıt tahsis edilen bellek sınırı içindedir; Logging kapatılması veya Clear log geçmişi ortadan kaldırabilir. Girdiler read-only incelenir; yeniden deney için uygun araca gönderilir. CSV export'ta **sıfır veya bir öğe seçimi bütün tabloyu dışa aktarır**; küçük paylaşım sanılan işlem bütün kaydı içerebilir. [Logger entries](https://portswigger.net/burp/documentation/desktop/tools/logger/entries). Bu davranış nedeniyle export öncesinde kapsam ve dosya içeriği kontrolü gerekir; hassas header/cookie'ler kalıcı eğitim notuna taşınmamalı.

Teşhis sırası: Logging açık mı → capture kuralı ne → view/search ne → bellek/clear etkisi var mı → doğru araç ve zaman mı? Bu sırayla elenen nedenleri kaydetmek, kayıp kayıtları gerçek yokluk kanıtına dönüştürmeyi önler.

<details><summary>Alıştırmalar ve çözüm</summary>

1. Capture'dan çıkarılan extension trafiği, view sıfırlanınca döner mi? Hayır; tutulmayan veri yoktur.
2. Tek öğeyi seçip CSV export yaptın; yalnız o öğe mi çıkar? Kaynağa göre sıfır veya bir seçimde bütün tablo. İşlemden önce bu özellik dikkate alınmalı.
3. Boş Logger için beş adımlı tanı yaz. Logging, capture, view/search, bellek/clear, araç/zaman. “Trafik yok” ancak bu kayıt sınırları içinde savunulabilecek bir gözlemdir.

</details>


## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Burp Logger](https://portswigger.net/burp/documentation/desktop/tools/logger)
- [Filtering Burp Logger](https://portswigger.net/burp/documentation/desktop/tools/logger/filter)
- [Working with Burp Logger entries](https://portswigger.net/burp/documentation/desktop/tools/logger/entries)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/logger)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/logger/filter)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/logger/entries)
