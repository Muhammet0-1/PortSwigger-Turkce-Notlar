---
id: ps-sfcc003bfd044
title: Harici Varlık URL'siyle Sunucu İsteği Yetkisi Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A11-01
- A11-02
- A10-01
- A10-03
kaynaklar:
- https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-perform-ssrf
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab/XML/dosya/ağ/OAST
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A11-01](../academy/ps-a11-01.md), [A11-02](../academy/ps-a11-02.md), [A10-01](../academy/ps-a10-01.md), [A10-03](../academy/ps-a10-03.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab/XML/dosya/ağ/OAST yok  

# Harici Varlık URL'siyle Sunucu İsteği Yetkisi Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-perform-ssrf) bu açıklamanın kaynağıdır. **APPRENTICE** seviyesindeki labın açıklaması, `Solution` ve varsa `Note`/`Hint` gövdesi okundu; canlı lab başlatılmadı. İngilizce başlık alias olarak korundu. Exact payload, sistem yolu, adres, credential, geçici değer ve OAST alanı kasaya alınmadı.

## Mekanizma ve korunacak ilişki

External entity HTTP URL’sine bağlıysa parser sunucu tarafında ikinci istek yapar. Uygulama entity değerini yansıttığında bu istek yanıtı ön uca taşınır ve labın simüle ettiği metadata ağacı okunabilir. Etki, parserın ağ çıkışı ile metadata servisinin ağ konumuna dayalı güveninin birleşimidir; XML özelliği tek başına credential etkisi değildir.

## Kamu çözümünün açıklamalı akışı

1. Normal stok XML’i yakalanır ve beklenmeyen ürün değerinin yanıtlandığı baseline kaydedilir.

2. External entity kaynağı labın simüle ettiği metadata köküne bağlanır; kesin adres ve payload burada saklanmaz.

3. Dönen yol bileşenleri birer API keşif ipucu olarak kullanılır ve her adımda yalnız lab ağacı içinde ilerlenir.

4. Kaynağın tamamlanma koşulu belirtilen credential alanının yanıtta görünmesidir; bu çalışma değeri almadı veya kullanmadı.

Akış kaynak mekanizmasını öğretir; çalıştırılmış bir XML payloadı, dosya okuma, upload, callback, tarama veya kullanıcı işlemi değildir. Tam DTD/XML ifadesi ve kaynağa özgü geçici değerler kopyalanmaz.

## Pozitif kontrol ret kontrolü ve alternatifler

Normal stok yanıtı ve lab dışına çıkmayan var olmayan metadata yolu karşılaştırılır. HTTP 200 tek başına doğru hizmet veya hassas veri değildir; response gövdesi ve yol bağlamı gerekir. Redirect, proxy hata sayfası ve ortak uygulama hatası alternatifleri elenir. Gerçek bulut metadata hedefi bu kamu labının kapsamı değildir.

Normal işlev, parser özelliğinin gerçekten çağrılması, dış kaynağın çözülmesi, değerin uygulama çıktısına taşınması ve labın tamamlanması ayrı kanıtlardır. Tek hata metni, literal XML etiketi veya korelasyonsuz ağ olayı bütün zinciri kanıtlamaz.

## Düzeltme ve tekrar sınama

Harici entity çözümlemesini kapat. Parser/fetcher ağ çıkışını loopback, private ve link-local hedeflerden egress policy ile ayır; metadata servisi de hop/identity gibi platforma uygun savunmalar uygulamalıdır. Uygulama parser çıktısını ham hataya yansıtmamalı ve credential kapsamı en az yetkiyle sınırlandırılmalıdır.

Düzeltme normal iş akışını korurken gereksiz parser yetkilerini fail-closed kapatmalı; parser sürümüne özgü ayarlar fixture ve regresyon testleriyle doğrulanmalıdır. Kâğıt üzerindeki model gerçek resolver, XML kütüphanesi, Burp veya Academy sonucu değildir.

## Alıştırmanın gerekçeli cevabı

Kontrollü lab bağlamında parserın o HTTP hedefinden cevap alabildiğini ve entity değerinin uygulamaya geri taşındığını destekler. Hassas credentialın varlığını, erişilebilir son yolu, credentialın geçerliliğini veya başka ağ hedeflerine erişimi henüz kanıtlamaz.

## Tamamlanma ve araç koşulu

Kamu labı, external entity URL çözümlemesini labın simüle ettiği instance metadata ağacına yönlendirip kaynakta istenen credential alanına ulaşmayı öğretir. Link-local adres, kesin API yolu ve geçici credential bu yapılandırmada tutulmaz; gerçek bulut servisine istek gönderilmez.

Kaynak Proxy/intercept ve Repeater kullanır; edition şartı belirtmez. Bu görev link-local hedefe veya başka bir ağa istek göndermedi.

İlgili dersler: [A11-01 - XML DTD Entity ve Çözümleyici Yetkisini Ayırmak](../academy/ps-a11-01.md) · [A11-02 - Yanıtta Görünen XXE İçin Dosya ve Sunucu İsteği Kanıtı](../academy/ps-a11-02.md) · [A10-01 - Sunucu İsteğinde Aktör Hedef ve Yetki Sınırlarını Ayırmak](../academy/ps-a10-01.md) · [A10-03 - Kör SSRF'de DNS HTTP ve Etki Kanıtını Ayırmak](../academy/ps-a10-03.md)

## Medya ve promosyon okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Lab başlatma, login, XML/DTD çalıştırma, gerçek dosya okuma, upload, iç adres isteği, Collaborator polling, payload veya tarama yapılmadı. Kullanıcının öğrenmesi ve Academy hesabı bilinmiyor. 3 community başlığına bağlı medya okunmadı/izlenmedi; 1 promosyon başlığı öğretim kapsamı dışında bırakıldı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/xxe/lab-exploiting-xxe-to-perform-ssrf)
