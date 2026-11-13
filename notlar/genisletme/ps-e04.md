---
id: ps-e04
title: Bambda filtre ve kolonlarında bağlam boş değer ve maliyet
tur: ders
seviye: orta
on_kosullar:
- E02
- B09
- PF02
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas/creating
- https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas/creating/troubleshooting
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; Montoya API referansı 2026.7
edition: Community / Professional; özelliğe göre kısıtlar metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [E02](ps-e02.md), [B09](../burp/ps-b09.md), [PF02](../temeller/ps-pf02.md)

**Seviye:** orta  
**Edition:** Community / Professional; özelliğe göre kısıtlar metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; Montoya API referansı 2026.7  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Bambda filtre ve kolonlarında bağlam boş değer ve maliyet

## Öğrenme hedefi

[E02 - Bambda BCheck Java check ve extension arasında seçim yapmak](ps-e02.md) ve [B09 - Logger ile araç trafiği ve kayıt sınırını doğrulamak](../burp/ps-b09.md) sonrasında küçük bir tablo scriptinin hangi girdi sözleşmesine göre çalıştığını açıklayabil. Filtre mantığı için boolean, null kontrolü ve kısa devreli koşullar yeterli ön bilgidir. Burada Bambda uygulanmadı; örnek algoritmalar sözde koddur.

## Function ve Location imzanın parçasıdır

Bambda library yeni script için Function ve Location seçtirir; araç içinden oluşturulan script de belirli bağlama bağlıdır. Derleme kontrolü bu seçime göre yapılır. [Creating scripts](https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas/creating) ve [Troubleshooting](https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas/creating/troubleshooting#compilation-errors). Bir HTTP history filtresindeki nesneleri WebSocket filtresinde aynı ad ve tipte varsaymak doğru değildir.

Özgün ihtiyaç: yalnız yanıtı bulunan ve gövdesi belirli boyut eşiğini aşan satırları görmek. Önce hangi byte gösteriminin sayıldığını belirleriz; decoded String.length ile teldeki body uzunluğu eşit olmayabilir. Filtre sonucu güvenlik bulgusu değil, inceleme önceliğidir.

```text
yanıt yoksa -> gösterme (bu örneğin tercihi)
yanıt varsa -> tanımlanan body boyutunu ölç
eşik aşılırsa -> göster
```

Bu üç satır runnable Bambda değildir; bağlama ait gerçek imza seçilip sonradan UI'de doğrulanmalıdır. Varsayımsal API çağrısını tam çalışan kod gibi vermek yerine algoritma ile ürün entegrasyonu ayrılıyor.

## Null durumunu veri yokluğundan ayır

Özgün fixture kümesinde M1 yanıtı bekleniyor, M2 boş gövdeyle tamamlandı, M3 büyük gövde içeriyor. M1 için “body=0” demek hiç yanıt gelmemesini boş içerikle birleştirir. Kolonda “bekleniyor/yok” ile “0 bayt” ayrı gösterilirse inceleme yanıltılmaz. Runtime hatası veren filtreyi false döndürerek sessiz gizlemek de sorunlu satırların görünmez kalmasına yol açabilir.

View filter'ın satırı gizlemesi kaydı silmek değildir; capture filter ise baştan kaydetmeyi etkiler. B09'daki ayrım script seçildiğinde de korunur. Büyük veya problemli mesajları capture aşamasında atarsan sonradan filtreyi gevşeterek geri getiremezsin. Yanlış Location seçimi bu yüzden yalnız görüntü sorunu olmayabilir.

## Toplam maliyet satır sayısıyla büyür

Belgeler yavaş scriptlerin Burp performansını etkileyebileceğini belirtir. [Creating scripts](https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas/creating). Özgün hesap: 20 bin satır için her çağrıda gereksiz bir megabaytlık kopya üretmek büyük geçici bellek baskısı yaratır. Bu ölçüm yapılmış Burp profili değil, maliyet modelidir.

Filtre içinde ağ isteği, sınırsız regex veya her satırda dosya açma gibi yan etkiler görevle ilgisiz olabilir. Boyut sınırı, tekrar kullanılabilir sabitler ve erken null dönüşü, iş yükünü girişe göre sınırlamaya yardım eder. Ama “erken dönüş” yanlış veriyi otomatik güvenli sayma yoluna dönüşmemelidir; görünüm tercihi açık yazılmalıdır.

## Derleme ve runtime teşhisi

Compilation errors ile runtime errors farklı aşamalardır. Araç içindeki logging paneli teşhise yardım eder; Bambda library editor logging arayüzünü sağlamaz. [Debugging scripts](https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas/creating/troubleshooting#debugging-scripts). Loga tüm response'u yazmak yerine tür, sayaç ve sınırlı hata etiketi kullanılabilir.

<details><summary>Alıştırmalar ve çözümler</summary>

1. Response yok ve body boş aynı mı? Hayır; ilkinde sonuç henüz yoktur, ikincisinde tamamlanmış boş içerik olabilir.
2. Filtre satırı gizledi. Trafik gitmedi mi? Hayır; görünüm filtresi gönderim engeli değildir.
3. M1/M2/M3 için çıktı tablosu yaz: yok, 0, eşik üstü. Her satıra hata/log beklentisi ekle; belirsizliği false altında sessizce kaybetme.

</details>


## Kaynak ve doğrulama

30 Ekim 2026 kamu belgelerine dayalı özgün anlatım. Burp içinde import, script çalıştırma veya extension yükleme yapılmadı. Bu notun örnekleri açıklama amaçlıdır; AP07 yerel Java testlerinin sınırı ayrıca yazılıdır. Kullanıcının ürün sürümü, lisansı ve öğrenme durumu bilinmiyor.

- [Creating scripts](https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas/creating)
- [Troubleshooting scripts](https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas/creating/troubleshooting)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas/creating)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/bambdas/creating/troubleshooting)
