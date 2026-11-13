---
id: ps-sb11258bd9b3d
title: Yerel DTD Yeniden Tanımıyla Hata Tabanlı Veri Alma Çözümü
tur: kaynak açıklaması
seviye: expert
on_kosullar:
- A11-03
- A11-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/xxe/blind/lab-xxe-trigger-error-message-by-repurposing-local-dtd
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab/XML/dosya/ağ/OAST
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A11-03](../academy/ps-a11-03.md), [A11-04](../academy/ps-a11-04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab/XML/dosya/ağ/OAST yok  

# Yerel DTD Yeniden Tanımıyla Hata Tabanlı Veri Alma Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/xxe/blind/lab-xxe-trigger-error-message-by-repurposing-local-dtd) bu açıklamanın kaynağıdır. **EXPERT** seviyesindeki labın açıklaması, `Solution` ve varsa `Note`/`Hint` gövdesi okundu; canlı lab başlatılmadı. İngilizce başlık alias olarak korundu. Exact payload, sistem yolu, adres, credential, geçici değer ve OAST alanı kasaya alınmadı.

## Mekanizma ve korunacak ilişki

Parser yerel external DTD’yi yüklerken internal subset, dış DTD’de tanımlı parameter entityyi yeniden tanımlayabilir. Yeniden tanım hata tabanlı entity zincirini içerdiğinde yerel dosya değeri var olmayan file yoluna yerleşir ve ayrıntılı parser hatasına taşınır. Etki, uygun yerel DTD dosyası/entity, entity çözümlemesi ve hata yayınlamanın birleşimidir.

## Kamu çözümünün açıklamalı akışı

1. Kamu kaynak gövdesi sunucuda belirli bir DTD’nin ve yeniden tanımlanabilir entitynin lab koşulu olduğunu açıklar.

2. Stok XML’ine yerel DTD referansı ve mevcut entity için hata tabanlı yeniden tanım eklenir; exact değerler burada tutulmaz.

3. Parser yerel DTD’yi okur, yeniden tanımı işler ve var olmayan kaynak üzerinden kontrollü hata üretir.

4. Kaynak tamamlanma sinyali sistem dosyası içeriğinin hata yanıtında görünmesidir; bu görev yalnız dokümanı okudu.

Akış kaynak mekanizmasını öğretir; çalıştırılmış bir XML payloadı, dosya okuma, upload, callback, tarama veya kullanıcı işlemi değildir. Tam DTD/XML ifadesi ve kaynağa özgü geçici değerler kopyalanmaz.

## Pozitif kontrol ret kontrolü ve alternatifler

Yerel DTD yolu bulunamadığında alınan hata, dosyanın yokluğuyla uyumludur fakat bütün dosya sistemini göstermez. DTD mevcut olsa bile uygun entity yoksa zincir çalışmaz. Sabit genel hata veri kanalını kapatabilir ama XXE’yi kapatmaz. Exact platform yolu ve entity adı ürün geneline taşınmaz.

Normal işlev, parser özelliğinin gerçekten çağrılması, dış kaynağın çözülmesi, değerin uygulama çıktısına taşınması ve labın tamamlanması ayrı kanıtlardır. Tek hata metni, literal XML etiketi veya korelasyonsuz ağ olayı bütün zinciri kanıtlamaz.

## Düzeltme ve tekrar sınama

External/local DTD ve parameter entity çözümlemesini parserda kapat; gerekmeyen DOCTYPE’u reddet. Parser hata ayrıntısını kullanıcıya döndürme. Düşük süreç yetkisi, salt okunur minimal dosya görünümü ve egress kısıtı savunma derinliği sağlar. Dağıtım imajındaki gereksiz DTD/paketleri kaldırmak yardımcıdır fakat kök parser ayarının yerine geçmez.

Düzeltme normal iş akışını korurken gereksiz parser yetkilerini fail-closed kapatmalı; parser sürümüne özgü ayarlar fixture ve regresyon testleriyle doğrulanmalıdır. Kâğıt üzerindeki model gerçek resolver, XML kütüphanesi, Burp veya Academy sonucu değildir.

## Alıştırmanın gerekçeli cevabı

Ayrıntılı hata ifşası ve harici/yerel kaynak çözümleme yeteneği sürüyor olabilir. Ancak yeniden tanımlanabilir uygun bir DTD/entity bulunduğu ve sistem dosyası içeriğinin hata kanalına taşınabildiği henüz kanıtlanmamıştır.

## Tamamlanma ve araç koşulu

Kamu labı, dış ağ erişimine ihtiyaç duymadan sunucuda kaynakça belirtilen mevcut DTD ve entityyi yeniden tanımlayıp sistem dosyası içeriğini parser hata mesajına taşımayı öğretir. Exact yerel yol/entity/payload kopyalanmadı; gerçek dosya keşfi veya okuma yapılmadı.

Kaynak Proxy/intercept ve Repeater kullanır; belirli edition söylemez. Yerel DTD yolu, entity adı ve exact payload bu yapılandırmada saklanmadı veya çalıştırılmadı.

İlgili dersler: [A11-03 - Kör XXE OAST Hata Kanalı ve DTD Sınırları](../academy/ps-a11-03.md) · [A11-04 - Gizli XML Yüzeyi XInclude Yükleme ve Güvenli Ayrıştırma](../academy/ps-a11-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Medya ve promosyon okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Lab başlatma, login, XML/DTD çalıştırma, gerçek dosya okuma, upload, iç adres isteği, Collaborator polling, payload veya tarama yapılmadı. Kullanıcının öğrenmesi ve Academy hesabı bilinmiyor. 3 community başlığına bağlı medya okunmadı/izlenmedi; 1 promosyon başlığı öğretim kapsamı dışında bırakıldı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/xxe/blind/lab-xxe-trigger-error-message-by-repurposing-local-dtd)
