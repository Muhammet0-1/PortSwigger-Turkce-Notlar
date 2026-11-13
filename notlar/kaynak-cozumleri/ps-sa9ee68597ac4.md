---
id: ps-sa9ee68597ac4
title: Yanıta Yansıyan Harici Varlıkla Dosya Okuma Sınırı Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A11-01
- A11-02
- PF01A
kaynaklar:
- https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-retrieve-files
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab/XML/dosya/ağ/OAST
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A11-01](../academy/ps-a11-01.md), [A11-02](../academy/ps-a11-02.md), [PF01A](../temeller/ps-pf01a.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab/XML/dosya/ağ/OAST yok  

# Yanıta Yansıyan Harici Varlıkla Dosya Okuma Sınırı Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-retrieve-files) bu açıklamanın kaynağıdır. **APPRENTICE** seviyesindeki labın açıklaması, `Solution` ve varsa `Note`/`Hint` gövdesi okundu; canlı lab başlatılmadı. İngilizce başlık alias olarak korundu. Exact payload, sistem yolu, adres, credential, geçici değer ve OAST alanı kasaya alınmadı.

## Mekanizma ve korunacak ilişki

Parser, uygulamanın ihtiyaç duymadığı harici entity özelliğini açık bıraktığında DTD içindeki kaynak URI’sini kendi süreç yetkisiyle çözebilir. Entity, uygulamanın geri yansıttığı XML veri düğümünde kullanılırsa dış kaynaktan okunan metin iş kuralı hatası gibi ön uç yanıtına taşınır. Kök neden yalnız XML kabulü değil; gereksiz DTD/entity değerlendirmesi ve sonucu güvenli veri gibi kullanmaktır.

## Kamu çözümünün açıklamalı akışı

1. Kamu çözümü ürün sayfasındaki stok isteğini yakalayıp normal XML biçimini baseline olarak inceler.

2. Kaynak, XML bildirimi ile kök eleman arasına labın atadığı yerel kaynağı temsil eden harici entity tanımı yerleştirir; exact tanım burada kopyalanmaz.

3. Yansıyan ürün değeri entity referansıyla değiştirilir ve yanıtın beklenmeyen değer bölümünde kaynak metni aranır.

4. Labın kaynakta belirtilen dosya içeriği görünürse dar tamamlanma koşulu sağlanır. Bu görevde yalnız kamu gövdesi okundu.

Akış kaynak mekanizmasını öğretir; çalıştırılmış bir XML payloadı, dosya okuma, upload, callback, tarama veya kullanıcı işlemi değildir. Tam DTD/XML ifadesi ve kaynağa özgü geçici değerler kopyalanmaz.

## Pozitif kontrol ret kontrolü ve alternatifler

Normal ürün kimliği pozitif işlev kontrolüdür. Tanımlanmış fakat kullanılmamış entity, var olmayan kaynak ve harici entity çözümlemesi kapalı parser negatif kontrolleridir. Aynı yanıt şablonunda yalnız sabit bir hata metni görülmesi dosyanın okunduğunu kanıtlamaz; beklenen sentetik işaret ve response bağlamı birlikte gerekir. Yetki kapsamı yalnız parser sürecinin okuyabildiği kaynaklarla sınırlıdır.

Normal işlev, parser özelliğinin gerçekten çağrılması, dış kaynağın çözülmesi, değerin uygulama çıktısına taşınması ve labın tamamlanması ayrı kanıtlardır. Tek hata metni, literal XML etiketi veya korelasyonsuz ağ olayı bütün zinciri kanıtlamaz.

## Düzeltme ve tekrar sınama

XML parserda DTD ve external general/parameter entity çözümlemesini kapat; gerekmiyorsa DOCTYPE’u reddet. Güvenli ayarı parser/API sürümüne özgü belgeler ve regresyon fixture’larıyla doğrula. Uygulama beklenmeyen stok değerini ham biçimde yanıtlamamalı; hata ayrıntısını sunucu logunda sınırlandırmalı ve düşük yetkili süreç/dosya izinleri kullanmalıdır.

Düzeltme normal iş akışını korurken gereksiz parser yetkilerini fail-closed kapatmalı; parser sürümüne özgü ayarlar fixture ve regresyon testleriyle doğrulanmalıdır. Kâğıt üzerindeki model gerçek resolver, XML kütüphanesi, Burp veya Academy sonucu değildir.

## Alıştırmanın gerekçeli cevabı

Gözlem: entity referansının bulunduğu alan dış kaynak metninin bir bölümünü yanıtladı. Kök neden hipotezi: parser harici kaynak çözümledi ve uygulama sonucu geri yansıttı. Kanıtlanmamış iddialar: başka dosyaların okunabildiği, yazma/kod yürütme bulunduğu veya süreç yetkisinin geniş olduğu; bunlar ayrı ve yetkili kanıt ister.

## Tamamlanma ve araç koşulu

Kamu labı, XML tabanlı stok kontrolünde harici bir varlığın kaynakta belirtilen sistem dosyasını okuyup beklenmeyen ürün değeri üzerinden yanıta yansımasını öğretir. Tamamlanma sınırı dosya içeriğinin lab yanıtında görünmesidir; bu çalışma exact payloadı saklamadı, dosya okumadı ve canlı istek göndermedi.

Kaynak Proxy/intercept ve Repeater akışını kullanır; belirli edition veya minimum sürüm söylemez. Exact payload kopyalanmadı ve istek çalıştırılmadı.

İlgili dersler: [A11-01 - XML DTD Entity ve Çözümleyici Yetkisini Ayırmak](../academy/ps-a11-01.md) · [A11-02 - Yanıtta Görünen XXE İçin Dosya ve Sunucu İsteği Kanıtı](../academy/ps-a11-02.md) · [PF01A - Form JSON XML ve Multipart Gövdelerini Karşılaştırmak](../temeller/ps-pf01a.md)

## Medya ve promosyon okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Lab başlatma, login, XML/DTD çalıştırma, gerçek dosya okuma, upload, iç adres isteği, Collaborator polling, payload veya tarama yapılmadı. Kullanıcının öğrenmesi ve Academy hesabı bilinmiyor. 4 community başlığına bağlı medya okunmadı/izlenmedi; 1 promosyon başlığı öğretim kapsamı dışında bırakıldı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-retrieve-files)
