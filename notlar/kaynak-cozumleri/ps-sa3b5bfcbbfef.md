---
id: ps-sa3b5bfcbbfef
title: Ek URL Çözümünün Kontrolden Sonra Anlamı Değiştirmesi Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A04-01
- A04-02
- A04-03
kaynaklar:
- https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode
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

# Ek URL Çözümünün Kontrolden Sonra Anlamı Değiştirmesi Çözümü

## Kaynak ve doğrulama sınırı

[Resmî Solution](https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode) kaynak olarak okundu. Bu anlatım tahsisli Academy labının çözümünü açıklar; mevcut bilgisayarda dosya okuma veya uzak instance testi yapılmadı. [Spoilersız rehber](../lab-rehberleri/ps-la3b5bfcbbfef.md).

## Açıklamalı kaynak akışı

1. Kaynak çözüm normal bir ürün görselini getiren isteği Burp'ta inceleyerek başlar. Endpoint'i ezberden uydurmak yerine labın gerçekten kullandığı istek esas alınır.
2. Yalnız filename parametresine aşağıdaki kaynak değeri verilir. Bu, sadece söz konusu bilerek zayıf lab'ın örneğidir.
3. Kaynağın beklenen sonucu lab sunucusunun /etc/passwd içeriğinin response'ta görünmesidir. Bir 200, dosya adı veya exception satırı bu içerik gözlemiyle aynı değildir. Burada bu sonucu gözlemlemedik.

~~~text
filename değeri: ..%252f..%252f..%252fetc/passwd
~~~

Bu parça shell komutu veya yerel dosya okuma talimatı değildir. Gerçek sistem dosyaları ve başka hedefler üzerinde uygulanmadı. Lab dışındaki bir sistem için kapsam veya etki kanıtı oluşturmaz.

## Hangi sınır ayrışıyor

Kaynak labın tanımı, filtre sonrası ek URL decode yapıldığını söyler. Denetlenen gösterim ile dosya erişiminde kullanılan gösterim bu yüzden farklılaşır. İşletim sisteminin URL decoding yaptığı genellemesi çıkarılmaz.

## Karşı kontroller ve başarısız deneme

Burp'un gönderdiği gerçek baytlarla editor'un okunabilir gösterimini ayrı tut. Otomatik encoding, planladığın tur sayısını değiştirebilir. Yalnız decode çıktısı güvenlik etkisi değildir.

Özgün deney çizelgesinde son nesne marker'ı, kaynak response'un türü ve normal görsel sonucu ayrı tutulur. İçerik yerine login veya hata şablonu geldiyse önce bağlamı düzelt. Aynı sonucun farklı adlarla tekrar görülmesi bağımsız kanıt sayılmaz. Kaynakta belirlenmiş minimum eğitim dosyasından daha geniş dosya keşfine geçmek bu dersin öğrenme hedefi değildir.

## Düzeltme ve yeniden test

Giriş biçimini bir kez tanımlı katmanda parse et; kontrol ile kullanım aynı anlamlı değer üzerinde olsun. Belirsiz veya gereksiz ikinci dönüşümü kaldır; son nesne sınırını ayrıca denetle.

Yeniden testte yalnız kaynak string'inin reddiyle yetinme: izinli görsel çalışmalı, yanlış nesne/actor kabul edilmemeli ve aynı kök sınırı farklı temsillerde korunmalıdır. PF07A'daki kendi geçici fixture modelini production dosya sandbox'ı olarak sunma; symlink yarışı ve platform farkları açık koşullardır.

## Alıştırmanın gerekçeli cevabı

Hayır. O yalnız iki tur dönüşümünü kanıtlar. Labın gerçek filter sırası ve dosya içeriği ayrıca gözlenmelidir.

[Dönüşüm sırası](../academy/ps-a04-02.md) · [Kök sınırı ve düzeltme](../academy/ps-a04-03.md)

**Durum:** Kaynak temelli çözüm hazırlandı. Canlı lab doğrulanmadı; kullanıcı öğrenmesi ve hesap durumu bilinmiyor. Dosya içeriği, credential veya gerçek kullanıcı bilgisi saklanmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode)
