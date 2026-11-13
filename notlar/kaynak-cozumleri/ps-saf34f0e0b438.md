---
id: ps-saf34f0e0b438
title: Uzantı Kontrolü ile Sonlandırıcı Yorumunun Ayrılması Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A04-01
- A04-02
- A04-03
kaynaklar:
- https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı; kaynak çözümü okundu, canlı lab
  doğrulanmadı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A04-01](../academy/ps-a04-01.md), [A04-02](../academy/ps-a04-02.md), [A04-03](../academy/ps-a04-03.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı; kaynak çözümü okundu, canlı lab doğrulanmadı  

# Uzantı Kontrolü ile Sonlandırıcı Yorumunun Ayrılması Çözümü

## Kaynak ve doğrulama sınırı

[Resmî Solution](https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass) kaynak olarak okundu. Bu anlatım tahsisli Academy labının çözümünü açıklar; mevcut bilgisayarda dosya okuma veya uzak instance testi yapılmadı. [Spoilersız rehber](../lab-rehberleri/ps-laf34f0e0b438.md).

## Açıklamalı kaynak akışı

1. Kaynak çözüm normal bir ürün görselini getiren isteği Burp'ta inceleyerek başlar. Endpoint'i ezberden uydurmak yerine labın gerçekten kullandığı istek esas alınır.
2. Yalnız filename parametresine aşağıdaki kaynak değeri verilir. Bu, sadece söz konusu bilerek zayıf lab'ın örneğidir.
3. Kaynağın beklenen sonucu lab sunucusunun /etc/passwd içeriğinin response'ta görünmesidir. Bir 200, dosya adı veya exception satırı bu içerik gözlemiyle aynı değildir. Burada bu sonucu gözlemlemedik.

~~~text
filename değeri: ../../../etc/passwd%00.png
~~~

Bu parça shell komutu veya yerel dosya okuma talimatı değildir. Gerçek sistem dosyaları ve başka hedefler üzerinde uygulanmadı. Lab dışındaki bir sistem için kapsam veya etki kanıtı oluşturmaz.

## Hangi sınır ayrışıyor

Lab çözümü son uzantıyı kontrol eden metinle yolun null sonlandırıcısına göre tüketildiği koşulu birleştirir. Bu, belirli eğitim ortamının özelliğidir; her dosya API'sinin null kabul ettiği veya aynı şekilde kestiği iddiası değildir.

## Karşı kontroller ve başarısız deneme

URL'deki yüzde gösterimi, decode sonrası null ve dosya API'sinin kabul/ret davranışı ayrı satırlardır. Runtime hata veriyorsa bu yolu başarı diye kaydetme; farklı parser'lara sonucu taşıma.

Özgün deney çizelgesinde son nesne marker'ı, kaynak response'un türü ve normal görsel sonucu ayrı tutulur. İçerik yerine login veya hata şablonu geldiyse önce bağlamı düzelt. Aynı sonucun farklı adlarla tekrar görülmesi bağımsız kanıt sayılmaz. Kaynakta belirlenmiş minimum eğitim dosyasından daha geniş dosya keşfine geçmek bu dersin öğrenme hedefi değildir.

## Düzeltme ve yeniden test

Yalnız uzantı denetimiyle depolama güvenliği kurma. Desteklenmeyen karakterleri sınırlarda reddet, tutarlı API sözleşmesi ve nesne→storage eşlemesi kullan; platformun gerçek dosya açma sınırını koru.

Yeniden testte yalnız kaynak string'inin reddiyle yetinme: izinli görsel çalışmalı, yanlış nesne/actor kabul edilmemeli ve aynı kök sınırı farklı temsillerde korunmalıdır. PF07A'daki kendi geçici fixture modelini production dosya sandbox'ı olarak sunma; symlink yarışı ve platform farkları açık koşullardır.

## Alıştırmanın gerekçeli cevabı

Hayır; lab belirli koşulu öğretir. Kaynak davranışıyla başka runtime'ın davranışı farklı olabilir. Sürüm ve API bağlamı belirtilmeden evrensel sonuç çıkarılmaz.

[Dönüşüm sırası](../academy/ps-a04-02.md) · [Kök sınırı ve düzeltme](../academy/ps-a04-03.md)

**Durum:** Kaynak temelli çözüm hazırlandı. Canlı lab doğrulanmadı; kullanıcı öğrenmesi ve hesap durumu bilinmiyor. Dosya içeriği, credential veya gerçek kullanıcı bilgisi saklanmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass)
