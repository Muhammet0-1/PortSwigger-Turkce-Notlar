---
id: ps-b35
title: Sequencer örneklemesinde token kaynağını ve dönüşümü denetlemek
tur: ders
seviye: orta
on_kosullar:
- PF03
- B33
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/sequencer/sample
- https://portswigger.net/burp/documentation/desktop/tools/sequencer/sample/live-capture
- https://portswigger.net/burp/documentation/desktop/settings/tools/sequencer
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community Edition
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF03](../temeller/ps-pf03.md), [B33](ps-b33.md)

**Seviye:** orta  
**Edition:** Professional ve Community Edition  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Sequencer örneklemesinde token kaynağını ve dönüşümü denetlemek

## Hedef ve ön koşul

[PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) ve [B33 - Decoder ile katman sırasını ve özgün baytları korumak](ps-b33.md) sonrasında istatistikten önce örneğin hangi tokenları temsil ettiğini açıkla. Sequencer Professional ve Community'dedir. Manuel yükleme ile canlı capture farklı işlemlerdir; bu ders yalnız önceden hazırlanmış sentetik kayıtların tasarımını ele alır.

## Toplamak ve analiz etmek ayrı aşamalardır

Live capture seçilen isteği tekrar gönderir; yanıtın cookie, form veya özel konumundan token çıkarır. Manuel yükleme ise satır başına bir token içeren mevcut örneği alır. [Örnek edinme](https://portswigger.net/burp/documentation/desktop/tools/sequencer/sample). Bu yüzden “rastgelelik analizi yapıyorum” ifadesi trafik izninin yerine geçmez. Token üreten işlem ayrıca hesap, bildirim veya sunucu durumunu değiştirebilir.

Özgün veri tasarımımızda her kayıt için sıra, beklenen yanıt türü ve çıkarılan değer tutulur. Altı yanıtın dördü eğitim tokenı, biri oturum süresi dolmuş sayfa, biri ağ hatası olsun. Yalnız ekranda bulunan bir metin aralığını kesmek, hata başlığını token sanabilir. Sayısal örnek büyüklüğü artarken ölçülen nesne yanlışlaşır.

## İstek sayısı token sayısı değildir

Capture penceresi istek, token ve hata sayaçlarını ayrı gösterir; durdurma, geçici duraklatma ve mevcut örneği analiz etme farklı kontrollerdir. [Capture durumu](https://portswigger.net/burp/documentation/desktop/tools/sequencer/sample/live-capture). Bir örnekleme defterinde bu üç sayıyı tek “deneme” sütununa indirgemek kaybın nedenini gizler.

Kaynak, analize 100 tokenla izin verildiğini fakat bunu ciddi sonuç için güvenilir saymadığını; genellikle 5.000 örnek kullanıldığını ve üst sınırın 20.000 olduğunu belirtir. Bu değerler otomatik güvenlik eşiği değildir. Yanlış alandan alınmış 5.000 örnek, doğru alandan alınmış küçük örneğin anlamını kazanmaz. Aynı tokenın tekrar kullanılması da yeni bağımsız üretimle karıştırılmamalıdır.

## Uzunluk filtresi gözlem seçimini değiştirir

Sequencer ayarları proje kapsamındadır. Capture paralelliği, aralık ve uzunluk sapması filtresi; analiz öncesi padding ve Base64 çözme ayrı ayarlardır. [Ayarlar](https://portswigger.net/burp/documentation/desktop/settings/tools/sequencer). Uzunluk filtresi hata metnini dışlayabilir; fakat gerçek değişken uzunluklu tokenları da örnekten çıkarabilir. Daha temiz görünen histogram her zaman daha temsilî örnek demek değildir.

Sentetik örnekte bir sürüm 12, diğer sürüm 16 karakter token üretsin. Sadece 16 karakteri tutarsak eski sürümün davranışını incelememiş oluruz. Bu bir başarısız analiz değil, daha dar bir analizdir; rapora hangi alt grubun kaldığı yazılır. Uç değerleri atma kararını sonucunu gördükten sonra gerekçesiz değiştirmek, istenen sonuca göre örnek seçmeye dönüşebilir.

## Padding ölçülen pozisyonu etkiler

Değişken uzunluklar eşitlenirken başa veya sona eklenen dolgu karakterleri farklı sütunlar oluşturur. `7` ve `27` sayısal örneğinde başa sıfır koymak `07/27`, sona koymak `70/27` üretir. Bunlar aynı hizalama değildir. Dolgunun yapay olduğunu kaydetmeden pozisyon bazlı düzensizliği üreticiye atfetmeyiz. Base64 çözümü de yalnız gerçekten o biçimde taşınan veriye uygulanır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. 800 istek ve 600 token görülüyor. 800 örneklik analiz denebilir mi? Hayır; elde edilen token sayısı, hatalar ve çıkarılamayan yanıtlar ayrılmalı.
2. Uzunluk filtresi 12 karakterleri attı. Sonuç iki sürümü kapsar mı? Hayır; 16 karakterli alt küme için yorum yapılabilir.
3. `7`, `27`, `127` için baştan ve sondan sıfırla üç karaktere tamamlama çizelgesi yaz. Baştan `007/027/127`, sondan `700/270/127` olur; pozisyon anlamı değiştiğinden ayar rapora eklenir.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Obtaining a token sample](https://portswigger.net/burp/documentation/desktop/tools/sequencer/sample)
- [Burp Sequencer live capture](https://portswigger.net/burp/documentation/desktop/tools/sequencer/sample/live-capture)
- [Sequencer settings](https://portswigger.net/burp/documentation/desktop/settings/tools/sequencer)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/sequencer/sample)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/sequencer/sample/live-capture)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/tools/sequencer)
