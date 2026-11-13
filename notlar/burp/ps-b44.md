---
id: ps-b44
title: Clickbandit kaydında tıklama hizası ve gerçek işlem etkisi
tur: ders
seviye: orta
on_kosullar:
- PF06
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/clickbandit
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community Edition
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF06](../temeller/ps-pf06.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Professional ve Community Edition  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Clickbandit kaydında tıklama hizası ve gerçek işlem etkisi

## Hedef ve ön koşul

[PF06 - Origin Site SOP CORS CSP ve postMessage Güven Sınırları](../temeller/ps-pf06.md) ve [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md) sonrasında clickjacking taslağını gerçek işlem etkisinden ayır. Clickbandit Professional/Community menüsünden alınan, tarayıcıda çalışan JavaScript aracıdır. Belgenin tarayıcı uyumluluğu sürüm bağımlıdır; yerel tarayıcıda çalıştırma yapılmadı. Hazır HTML üretilmedi ve gerçek sayfaya script yapıştırılmadı.

## Kayıt işlemi de hedefte işlem yapabilir

Clickbandit tarayıcıdaki eylemleri kaydedip üst üste yerleştirilen UI içeren HTML üretir. Kayıt sırasında tıklamalar normalde hedef sayfa tarafından işlenir; Disable click actions ayrı seçenektir. [Kayıt davranışı](https://portswigger.net/burp/documentation/desktop/tools/clickbandit#running-an-attack). Bu nedenle kayıt düğmesine basmak güvenli simülasyon garantisi değildir.

Özgün yerel eğitim taslağında tek işlem “kartı maviye boya” olsun. Gerçek ödeme veya hesap kapatma düğmesi yerine böyle zararsız bir durum değişimini seçmek, hangi etkinin ölçüldüğünü açık tutar. Kayıt sırasında tıklama kapalıysa ise gerçek kartın değişmesi gösterilmemiş olur; yalnız geometrik dizi hazırlanmıştır. Bu iki aşama birbirine karıştırılmaz.

## Görsel örtüşme gerekli bağlamın tamamı değildir

Bir overlay'in düğmeyle aynı noktaya gelmesi tek başına başarılı yetkisiz işlem göstermez. Frame'in yüklenebilmesi, oturum bağlamı, kullanıcı etkileşiminin doğru hedefe ulaşması ve sunucunun işlemi kabul etmesi ayrı halkalardır. PF06'da ele alınan frame ve cookie politikaları bu halkaları etkileyebilir. Burp'un kaydettiği tıklama yolu uygulama için izin oluşturmaz.

Özgün karşıörnekte düğme iframe'de görünür, tıklama doğru yere gelir, ama session yoktur ve uygulama yalnız giriş ekranına döner. Ekran görüntüsü hizayı gösterir; hesap işlemi etkisini göstermez. Başka senaryoda session vardır ama işlem tekrar kimlik doğrulama ister. İki durumda da “PoC dosyası oluştu” başarı ölçütü eksiktir.

## Sandbox ve sayfa boyutu deney koşuludur

Sandbox iframe seçeneği frame-buster davranışıyla ilgili bir test ayarıdır. Sandbox, sunucunun CSP frame-ancestors veya X-Frame-Options kuralını genel olarak etkisiz kılan bir yetki değildir. Ayrıca sandbox sayfanın kendi davranışlarını değiştirebilir. Bu nedenle rapor kullandığı frame özelliklerini ve normal koşullardan farkını açıklar.

Pencere boyutu, zoom, metin büyüklüğü ve dinamik içerik tıklama koordinatını değiştirebilir. Özgün taslakta küçük ekranda düğme alt satıra kayıyorsa masaüstü koordinatları aynı eylemi vurmayabilir. Yeniden üretilebilir açıklama yalnız “üç kez tıkla” demez; görünüm ölçüsü, beklenen hedef ve her adım sonrası durumu yazar. Burada bu görsel doğrulama yapılmadı.

## Üretilen HTML de incelenecek bir çıktıdır

Kaynak, güvenilmeyen sayfanın JavaScript'inin Clickbandit çıktısını değiştirebileceğini belirtir. [Kurulum ve çıktı](https://portswigger.net/burp/documentation/desktop/tools/clickbandit). Save ile dosya alınması, dosyanın güvenli veya doğru olduğuna dair bağımsız kontrol değildir. Eğitim tesliminde çıktı yalnız yetkili yerel koşulları içermeli; dış adres, beklenmeyen script veya hassas değer taşımamalıdır. Bu derste dosya oluşturulmadığı için çıktı incelemesi yapılmış sayılmaz.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Kayıt sırasında düğmeye basmak gerçek işlem yapabilir mi? Evet; varsayılan click davranışı normal hedef eylemini çalıştırabilir.
2. Overlay hizalı ama iframe'de login var. Hesap işlemi gösterildi mi? Hayır; gerekli oturum/işlem halkası eksik.
3. Zararsız kart rengi örneği için görünüm, frame koşulu, tıklama ve durum sonrası sütunları yaz. Geometri ile gözlenen etki ayrı kaydolunca başarısızlığın hangi halkada olduğu anlaşılır.

</details>


## Academy ile mekanizmayı derinleştir

- [Görsel hiza, oturum ve işlem kanıtı](../academy/ps-a18-01.md): Clickbandit kaydını beş halkalı kanıt modeliyle değerlendir.
- [Ön doldurma, sandbox ve çok adımlı akış](../academy/ps-a18-02.md): Form ve script yeteneklerini, ilk tıklamayla son durumu ayrı incele.
- [CSP frame-ancestors ve X-Frame-Options](../academy/ps-a18-03.md): Gömülen belgenin politikasını bütün ancestor zincirine göre yorumla.

Bu derslerdeki lab rehberleri çözümlerden ayrı tutulur; kaynak anlatımı gerçek browser/lab doğrulaması değildir.

## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Burp Clickbandit](https://portswigger.net/burp/documentation/desktop/tools/clickbandit)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/clickbandit)
