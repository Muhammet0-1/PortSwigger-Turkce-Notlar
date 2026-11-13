---
id: ps-sc592d3e50c3c
title: Origin Yansıtmasını Browser Okuma Kanıtından Ayırmak Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A17-02
- A17-03
kaynaklar:
- https://portswigger.net/web-security/cors/lab-basic-origin-reflection-attack
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı; kaynak çözümü okundu, canlı lab
  doğrulanmadı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A17-02](../academy/ps-a17-02.md), [A17-03](../academy/ps-a17-03.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı; kaynak çözümü okundu, canlı lab doğrulanmadı  

# Origin Yansıtmasını Browser Okuma Kanıtından Ayırmak Çözümü

## Kaynak çözümünün sınırı

[Resmî açıklama ve Solution](https://portswigger.net/web-security/cors/lab-basic-origin-reflection-attack) okundu. Bu not özgün açıklamadır; gerçek lab HTTP kaydı veya başarılı çözüm kanıtı değildir. [Spoilersız rehbere dön](../lab-rehberleri/ps-lc592d3e50c3c.md).

## Kaynak akışı

1. Resmî çözüm hesap sayfasının /accountDetails AJAX isteğini belirler; ACAC başlığını inceler.
2. Repeater'da farklı Origin ekleyerek ACAO yansımasını gözler. Bu aşama yalnız header davranışını gösterir.
3. Labın exploit server'ındaki script withCredentials kullanarak aynı kaynağı browser'dan okur. Resmî çözüm okunan lab yanıtını yine labın kendi log sayfasına taşır; View ile kendi eğitim hesabı, Deliver ile eğitim aktörü akışı ayrı incelenir.
4. Resmî tamamlanma koşulu eğitim administrator API key değerinin çözüm alanına verilmesidir. Bu görevde istek gönderilmedi, anahtar alınmadı veya lab sonucu kaydedilmedi.

## Açıklama parçası

~~~javascript
// Açıklama amaçlı okunabilirlik kontrolü; gerçek key yazdırmaz veya göndermez.
const response = await fetch("https://LAB_HOST/accountDetails", {
  credentials: "include"
});
const text = await response.text();
console.log({readable: true, bytes: new TextEncoder().encode(text).length});
~~~

Bu parça çalıştırılmadı. LAB_HOST yer tutucudur; yalnız ilgili tahsisli labın URL'si anlamlıdır. Body uzunluğu göstergesi API key kimliğini veya hedeflenen hesabın sonucunu kanıtlamaz. Kaynağın son adımı için gerçek labın kendi koşulu ayrı incelenir. Bu not, hassas yanıtı dış sunucuya gönderen genel amaçlı araç üretmez; örnekler kavram ayrımını gösterir.

## Güven sınırını açıkla

Header politikası dış origin'i güvenilen okuyucu kabul ederse ve browser credential/response koşulları birlikte sağlanırsa özel body paylaşılabilir. Normal HTTP istemcisinin aynı body'yi görmesi bunu tek başına kanıtlamaz. A17-02 yerel deneyinde gönderme/okuma ayrımı bu nedenle iki ölçümle tutulur.

## Başarısız denemeleri teşhis et

ACAC eksikliği, cookie'nin uygun olmaması, yanlış hesap veya CORS hatası farklı halkalardır. “Body boş” sonucunu doğrudan origin policy'sine atama. Tek örnek origin'in kabulünü bütün olası origin'lerin kabulü diye deneysel genelleme; labın kusur tanımı ile kendi gözlemini ayır.

Özgün karşı kontrol olarak aynı normal isteğin izinli origin'deki sonucunu sakla. Test varyantında tek koşulu değiştir; önceki hesabın cevabını yeni aktörün sonucu gibi etiketleme. Deney tekrarında kaynak ve response sahibi aynı kalmalıdır. Browser console hatasını, server ret yanıtını ve network ulaşım hatasını aynı durum sayma.

## Kök düzeltme ve yeniden test

Origin'i dar exact allowlist ile denetle; private response için server actor/nesne yetkisini koru. İzinli frontend pozitif kontrol, başka origin negatif kontroldür. Bir header adı silmek yerine veri paylaşım sözleşmesini düzelt.

## Alıştırmanın gerekçeli cevabı

Browser'ın gerçek origin ve credential bağlamında body'yi script'e açtığı kanıtı eksik. Repeater SOP/CORS uygulayan belge script'i değildir.

[Yerel gönderme ve okuma deneyi](../academy/ps-a17-02.md) · [Origin politikası ve güven zinciri](../academy/ps-a17-03.md)

**Durum:** Kaynak temelli çözüm hazırlandı; canlı lab ve kullanıcı hesap ilerlemesi doğrulanmadı. Hiçbir lab credential veya API key değeri saklanmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cors/lab-basic-origin-reflection-attack)
