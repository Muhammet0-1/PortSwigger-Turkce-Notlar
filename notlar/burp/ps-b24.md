---
id: ps-b24
title: Stateful crawl ile URL listesinden gezinme grafiğine geçmek
tur: ders
seviye: orta
on_kosullar:
- B23
- PF11
kaynaklar:
- https://portswigger.net/burp/documentation/scanner/crawling
- https://portswigger.net/burp/documentation/scanner/scan-configurations/crawl-settings
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Professional / DAST; masaüstü UI adımları Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B23](ps-b23.md), [PF11](../temeller/ps-pf11.md)

**Seviye:** orta  
**Edition:** Professional / DAST; masaüstü UI adımları Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Stateful crawl ile URL listesinden gezinme grafiğine geçmek

## Hedef ve ön koşul

[B23 - Scanner görevini crawl audit ve izin kapsamına ayırmak](ps-b23.md) ve uygulama durumu bilgisiyle aynı URL'nin neden birden fazla işlev durumunu temsil edebildiğini açıkla. Professional/DAST crawl modeli kaynakla incelendi; tarayıcı veya crawler başlatılmadı. Bu dersin sepeti yalnız kâğıt üzerinde bir durum makinesidir.

## Düğüm URL değil erişilmiş bağlamdır

Normal crawler içerik ve gezinme ilişkileriyle yönlü bir grafik kurar; geçici URL değişimlerini ve aynı URL'deki farklı durumları ele almaya çalışır. Bekleyen adıma ulaşırken yolu yeniden yürüyebilir. [Crawling](https://portswigger.net/burp/documentation/scanner/crawling#core-approach). Bu yüzden “100 farklı URL buldu” ile “100 farklı uygulama durumunu test etti” eşdeğer ölçüler değildir.

Özgün modelde `/training/cart` önce boş sepet gösterir. `/training/add` işlemi sepeti doldurur, aynı cart adresi artık miktar güncelleme formu içerir. Sadece URL kümesini tutan değerlendirme iki görünümü birleştirir; state tablosu ise önceki eylemi saklar:

| Durum | Önceki eylem | Cart yanıtı | Açılan işlev |
|---|---|---|---|
| S0 | Yeni oturum | Boş | Ürünlere dön |
| S1 | Sentetik ürün ekleme | Tek satır | Miktar güncelle |
| S2 | Satırı kaldırma | Boş | Ürünlere dön |

S0 ve S2'nin aynı görünmesi, bütün uygulama durumunun eşit olduğunu kanıtlamaz; örneğin geçmiş işlemler farklı olabilir. Crawler'ın bulduğu grafiği uygulamanın tam biçimsel modeli olarak sunmamak gerekir.

## Yol derinliği kapsamı değiştirir

Maximum crawl depth gezinme geçişlerini sınırlar. Süre, benzersiz konum ve HTTP istek sayısı da crawl limitleridir. [Crawl ayarları](https://portswigger.net/burp/documentation/scanner/scan-configurations/crawl-settings#crawl-limits). Üç adımlık eğitim akışında sınır iki olursa son form görünmeyebilir. Son formda bulgu olmaması, formun güvenli olduğu sonucu vermez; henüz erişilmemiş olabilir.

Normal stratejiden farklı olarak **Fastest**, durumu resetleyip yol yürümeyi bırakır ve sayfaları doğrudan ister; başlangıç cookie jar değerlerini kullanır. Bu istisna, “crawler her zaman yolu yeniden kurar” genellemesini bozar. [Strateji farkı](https://portswigger.net/burp/documentation/scanner/scan-configurations/crawl-settings#crawl-strategy). Daha hızlı biten iki taramayı yalnız süreyle kıyaslamak, erişilen durumların eşitliğini gizler.

## Değişken içerik ve tarayıcı bağımlılığı

Her yenilemede saat yazısının değişmesi ile sepetin boş/dolu olması aynı değişim türü değildir. İlki gezinme açısından gürültü olabilir, ikincisi yeni işlev açar. Crawler volatile content'i ayırmaya çalışır; bunun başarılı olduğunu varsaymak yerine beklenen kritik durumlarla crawl kaydını karşılaştırırız. Tarayıcı destekli gezinme JavaScript'in oluşturduğu bağlantı ve olayları da işleyebilir. [Volatile content ve browser](https://portswigger.net/burp/documentation/scanner/crawling#crawling-volatile-content).

Sentetik bir SPA'da butona basılmadan `/training/details` isteği oluşmuyorsa ham HTML'de link bulunmaması ekranın gereksiz olduğu anlamına gelmez. Browser devre dışı profil, aynı test kapsamına otomatik olarak eşit kabul edilemez. Diğer taraftan animasyon veya saat değişimini ayrı işlev saymak da kapsamı şişirir.

## Çözümlü kontrol tasarımı

<details><summary>Alıştırmalar ve gerekçeler</summary>

1. Aynı URL iki farklı form döndürüyor. Tek düğüm yeterli mi? Gezinme ve durum etkisi kayboluyorsa hayır; önceki eylem ve erişilen form ayrı kaydedilir.
2. Derinlik iki, hedef akış üç geçiş. Sıfır bulgu ne söyler? Son durum hakkında güvence söylemez. Limit ve eksik adım rapora yazılır.
3. S0→S1→S2 akışına her yanıtta değişen saat ekle ve hangi farkların yeni işlev açtığını işaretle. Sepet satırı işlev farkı, saat ise bu senaryoda gürültüdür. Bu ayrım eldeki varsayımdır; gerçek uygulamada saate bağlı iş kuralı varsa yeniden değerlendirilir.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde kamu belge gövdeleri okunarak özgün eğitim sentezi yazıldı. Burp açılmadı; tarama, login, health check veya OAST etkileşimi çalıştırılmadı. Örnekler tasarım ve açıklama amaçlıdır. Yerel ürün sürümü, lisans ve kullanıcı öğrenme durumu bilinmiyor.

- [Crawling](https://portswigger.net/burp/documentation/scanner/crawling)
- [Crawl settings](https://portswigger.net/burp/documentation/scanner/scan-configurations/crawl-settings)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/scanner/crawling)
- [portswigger.net](https://portswigger.net/burp/documentation/scanner/scan-configurations/crawl-settings)
