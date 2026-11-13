---
id: ps-sef9f4e22b51a
title: HTTP Alt Origin Güveni ile HTTPS API Okuma Zinciri Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A17-02
- A17-03
kaynaklar:
- https://portswigger.net/web-security/cors/lab-breaking-https-attack
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı; kaynak çözümü okundu, canlı lab
  doğrulanmadı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A17-02](../academy/ps-a17-02.md), [A17-03](../academy/ps-a17-03.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı; kaynak çözümü okundu, canlı lab doğrulanmadı  

# HTTP Alt Origin Güveni ile HTTPS API Okuma Zinciri Çözümü

## Kaynak çözümünün sınırı

[Resmî açıklama ve Solution](https://portswigger.net/web-security/cors/lab-breaking-https-attack) okundu. Bu not özgün açıklamadır; gerçek lab HTTP kaydı veya başarılı çözüm kanıtı değildir. [Spoilersız rehbere dön](../lab-rehberleri/ps-lef9f4e22b51a.md).

## Kaynak akışı

1. Resmî çözüm /accountDetails için HTTP alt origin'inin kabulünü inceler; ardından ürün sayfasındaki Check stock işlevinin HTTP stock alt alanında açıldığını belirler.
2. Bu labda productId parametresinin XSS yolu, güvenilen HTTP origin'inde script çalıştırmak için kullanılır. Kamu Hint bölümünde MITM yapılamadığı açıkça yazılıdır; çözüm XSS halkasına dayanır.
3. Bu origin'deki script, HTTPS hesap API'sini credential ile okuyup labın kendi exploit server loguna taşır. Resmî tamamlanma koşulu eğitim aktörünün API key değerinin sunulmasıdır. Burada HTTP alt origin'e gidilmedi, XSS veya CORS isteği çalıştırılmadı.

## Açıklama parçası

~~~text
Güven zinciri (kaynak temelli, çalıştırılmadı):
HTTP stock belgesindeki girdi -> o origin'de script bağlamı
-> HTTPS /accountDetails için CORS paylaşımı
-> labın belirlediği eğitim aktörünün yanıtı
~~~

Bu parça çalıştırılmadı. LAB_HOST yer tutucudur; yalnız ilgili tahsisli labın URL'si anlamlıdır. Body uzunluğu göstergesi API key kimliğini veya hedeflenen hesabın sonucunu kanıtlamaz. Kaynağın son adımı için gerçek labın kendi koşulu ayrı incelenir. Bu not, hassas yanıtı dış sunucuya gönderen genel amaçlı araç üretmez; örnekler kavram ayrımını gösterir.

## Güven sınırını açıkla

HTTPS bağlantısının şifrelemesi ile ona okuma yetkisi verilen origin'in kod güveni ayrı katmanlardır. Kusur zinciri, güvenilen bağlamdaki script'in mevcut paylaşımı kullanmasıdır; TLS anahtarının kırıldığı veya ağın bütünüyle ele geçirildiği iddia edilmez. XSS ve response paylaşımı ayrı pozitif/negatif kontrollere ihtiyaç duyar.

## Başarısız denemeleri teşhis et

Bir HTTP alt sayfası görmek orada script çalıştırılabildiği anlamına gelmez. XSS göstergesi de private API body'sinin okunduğunu tek başına kanıtlamaz. Birden fazla iç içe URL/JavaScript bağlamında encoding katmanları karışabilir; gönderilen gerçek değer ve ortaya çıkan origin ayrı incelenir.

Özgün karşı kontrol olarak aynı normal isteğin izinli origin'deki sonucunu sakla. Test varyantında tek koşulu değiştir; önceki hesabın cevabını yeni aktörün sonucu gibi etiketleme. Deney tekrarında kaynak ve response sahibi aynı kalmalıdır. Browser console hatasını, server ret yanıtını ve network ulaşım hatasını aynı durum sayma.

## Kök düzeltme ve yeniden test

Güven listesini yalnız gereken güvenli exact origin'lerle sınırla; HTTP alt uygulamadaki XSS veri/kod sınırını ayrıca düzelt. Yalnız ana API'nin HTTPS olması zincirin diğer katmanını düzeltmez. Yeniden testte meşru HTTPS frontend çalışmalı, izin verilmeyen HTTP origin private body okuyamamalıdır.

## Alıştırmanın gerekçeli cevabı

Hayır. Bu belirli zincirin kod halkası kesilmiş olabilir; gereğinden geniş origin güveni bağımsız tasarım konusu olarak incelenmelidir.

[Yerel gönderme ve okuma deneyi](../academy/ps-a17-02.md) · [Origin politikası ve güven zinciri](../academy/ps-a17-03.md)

**Durum:** Kaynak temelli çözüm hazırlandı; canlı lab ve kullanıcı hesap ilerlemesi doğrulanmadı. Hiçbir lab credential veya API key değeri saklanmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cors/lab-breaking-https-attack)
