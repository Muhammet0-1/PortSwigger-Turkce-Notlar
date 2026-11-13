---
id: ps-e08
title: Derleme fake test ve Burp çalışma doğrulamasını ayırmak
tur: ders
seviye: orta
on_kosullar:
- E03
- E05
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/loading-in-burp
- https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/debugging
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; Montoya API referansı 2026.7
edition: Community / Professional; özelliğe göre kısıtlar metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [E03](ps-e03.md), [E05](ps-e05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Community / Professional; özelliğe göre kısıtlar metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; Montoya API referansı 2026.7  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Derleme fake test ve Burp çalışma doğrulamasını ayırmak

## Hedef

[E03 - Montoya başlangıcı Java hedefi ve extension yaşam döngüsü](ps-e03.md) ve [E05 - Custom action içinde seçim dönüşüm ve editör durumunu ayırmak](ps-e05.md) sonrasında “çalışıyor” ifadesini tekrarlanabilir, katmanı belli kanıta dönüştür. Java compile, unit test, fake adapter testi ve gerçek Burp entegrasyonu farklı soruları yanıtlar. Bu dersin hedefi hata çıktısını ezberlemek değil, başarısızlığın sınırını daraltmaktır.

## Dört doğrulama katmanı

| Katman | AP07'de soru | Kanıtlayamadığı |
|---|---|---|
| Derleme | Kaynak gerçek Montoya arayüzüne uyuyor mu? | Kurulu Burp sürümünde çalışma |
| Saf çekirdek | Tek decode, UTF-8 ve boyut sınırı doğru mu? | Ürün UI davranışı |
| Fake Montoya ve EDT | Beklenen kayıtlar ve panel eylemleri var mı? | Burp host yaşam döngüsünün tamamı |
| Burp içi test | Gerçek hostta yükleme ve kullanım doğru mu? | Bütün uygulama/iş akışları |

İlk üçü yerelde uygulanabilir; dördüncüsü bu çalışmada yapılmadı. Sahte nesne testinde HTTP/AI/shell API'lerine erişim olursa test hata verir. Bu, incelenen adaptörün sözleşmesini sınar; her olası JVM davranışı için matematiksel ağsızlık ispatı değildir.

## Kaynak ile yüklenen JAR eşleşmeli

Belge JAR'ın yeniden derlenmesini ve extension'ın yeniden yüklenmesini ayrı adımlar olarak anlatır; otomatik reload seçeneği vardır. [Loading and reloading](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/loading-in-burp). Editörde kaynak değişti diye host'un eski sınıfları kullanmayı bıraktığı varsayılmaz.

Özgün hata örneğinde decode fonksiyonu düzeltiliyor ama yüklenen JAR başka klasörde. Unit test yeni kaynakta geçerken UI eski hatayı gösteriyor. Teşhis algoritmayı tekrar yazmak değildir: kaynak sürümü, üretilen dosya yolu, hash ve yüklenen dosya eşleştirilir. AP07 build çıktısının kasadan ayrı tutulması bu yolu açıkça yazmayı gerektirir.

## Debugger bir gözlem aracıdır

Resmî remote debugging akışı IDE'nin ayrı Burp JVM'ine bağlanmasını, doğru host/port ve source-JAR eşleşmesini gerektirir. [Debugging guide](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/debugging). Burada debugger açılmadı, port dinlenmedi. Belgedeki örnek komutu çalıştırılmış sonuç gibi sunmuyoruz.

Özgün yerel tasarımda ihtiyaç duyulursa debugger yalnız loopback'e bağlanacak şekilde değerlendirilir; bütün ağ arayüzlerine dinleme açmak “aynı makine” ihtiyacından çıkmaz. Breakpoint'e gelmemek ise her zaman metodun çağrılmadığı anlamına gelmez: eski bytecode, farklı classloader veya yanlış kaynak olabilir. Bu alternatifler kanıtla daraltılır.

## Hata durumunda girdi sızdırma

Bir hata raporuna tüm request'i eklemek teşhisi kolaylaştırıyor gibi görünebilir; Authorization, Cookie veya body içindeki secret'ları da taşıyabilir. AP07 hata mesajları yalnız hata türünü söyler. Analiz özeti header değerlerini, başlangıç satırını ve body'yi yazmaz; percent dönüşüm çıktısı ise kullanıcının verdiği metnin dönüşümüdür ve secret temizleyici değildir.

Özgün negatif testte query'ye `FAKE_SECRET`, header'a `FAKE_AUTH` koyulur. Özet bu dizgeleri içermemelidir. Bu sentetik değerlerin kullanılmasının nedeni gerçek credential gerekmeksizin çıktı sözleşmesini sınamaktır. Dönüşüm panelinde secret yapıştırırsan bunun yerel çıktıda görünmesi mümkündür; bu yüzden iki işlevin veri sözleşmesi aynı sayılmaz.

## Alıştırmalar

<details><summary>Üç görev ve gerekçeli çözüm</summary>

1. Fake adapter testi geçti. Burp'te yükleme doğrulandı mı? Hayır; gerçek host çağrı sırası ve UI henüz denenmedi.
2. Kaynak düzeldi, UI eski hatayı sürdürüyor. İlk kayıt? Üretilen/yüklenen JAR yolu ve hash; daha fazla rastgele kod değişimi değil.
3. Derleme, çekirdek, adapter ve host için ayrı durum çizelgesi yaz. Son satırı “doğrulanamadı” bırakmak, ilk üç başarının değerini azaltmaz; iddiayı doğru sınırlar.

</details>


## Kaynak ve doğrulama

30 Ekim 2026 kamu belgelerine dayalı özgün anlatım. Burp içinde import, script çalıştırma veya extension yükleme yapılmadı. Bu notun örnekleri açıklama amaçlıdır; AP07 yerel Java testlerinin sınırı ayrıca yazılıdır. Kullanıcının ürün sürümü, lisansı ve öğrenme durumu bilinmiyor.

- [Loading your extension in Burp](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/loading-in-burp)
- [Setting up remote debugging for Burp extensions](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/debugging)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/loading-in-burp)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/extensions/creating/debugging)
