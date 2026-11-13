---
id: ps-sdf9e9777f9b5
title: URL ile Hazırlanan Form Değeri ve Yanıltıcı Onay Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A18-02
kaynaklar:
- https://portswigger.net/web-security/clickjacking/lab-prefilled-form-input
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı; kaynak çözümü okundu, canlı lab
  doğrulanmadı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A18-02](../academy/ps-a18-02.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı; kaynak çözümü okundu, canlı lab doğrulanmadı  

# URL ile Hazırlanan Form Değeri ve Yanıltıcı Onay Çözümü

## Çözüm sınırı

Bu not ayrı çözüm alanıdır. [Resmî lab](https://portswigger.net/web-security/clickjacking/lab-prefilled-form-input) açıklaması ve Solution bölümü okunarak yazıldı; canlı instance üzerinde uygulanmadı. [Önce spoilersız rehber](../lab-rehberleri/ps-ldf9e9777f9b5.md).

## Kaynak akışı ve gerekçesi

1. Kaynak çözüm, /my-account?email=... ile e-posta alanını hazırlayıp Update email düğmesini hizalar.
2. Frame'in ölçüsü, konumu ve görünürlüğü aynı viewport'ta incelenir; labın decoy metni Click me olur.
3. Kaynak, denemede kendi hesabına yazılmış e-posta adresinin son eğitim aktörü için yeniden kullanılamayabileceğini açıklar. Kullanılmayan ayrı fixture değeri seçilir, Store ardından Deliver uygulanır; başarı koşulu eğitim hesabındaki e-posta değişikliğidir. Burada hesap veya form değiştirilmedi.

## Temsilî parça ve kullanım bağlamı

~~~html
<!-- Önceki iskelette yalnız bu frame URL bileşeni değişir. -->
<iframe src="https://LAB_HOST/my-account?email=reader%40example.test"
        title="Eğitim formu"></iframe>
~~~

Bu parça çalıştırılmış PoC değildir. LAB_HOST ve ölçü adları yer tutucudur; kendi tahsisli lab bağlamında gerçek ölçümle belirlenir. Koordinatlar sürüm, ekran ve oturuma göre değişir. [Temel katman iskeleti](ps-sbfa5cced909f.md) ortak hiza yapısını gösterir. Bu parçayı görmek browser davranışının doğrulandığı anlamına gelmez.

## Neden çalışabilir ve neyi kanıtlamaz

Query, bir değer önerisi taşır; onu son duruma dönüştüren yol form submit ve uygulamanın kabulüdür. Ekranda marker görünmesiyle depolanan değerin değişmesini tek sonuç saymamak temel derstir.

## Başarısızlıkları ayır

E-posta benzersizliği nedeniyle reddi hiza hatası sanma. Yanlış URL encoding, oturum eksikliği ve önceden kullanılmış fixture birbirinden bağımsızdır. Önce gönderilen gerçek alanı, sonra iş kuralı cevabını incele.

## Düzeltme ve yeniden test

A18-03 gömme politikasına ek olarak önemli hesap alanlarının değişikliğini uygun yeniden doğrulama ve açık değişiklik özetiyle koru. Query ön doldurmasını kaldırmak bu yolu azaltır; diğer yanlış onay yollarını otomatik çözmez.

## Alıştırmanın cevabı

Formun gerçekten bu değeri gönderip göndermediği ve sunucunun değişikliği kabul edip etmediği.

[Mekanizma dersi](../academy/ps-a18-02.md) · [Gömme politikası](../academy/ps-a18-03.md)

**Durum:** Kaynak temelli anlatım hazırlandı. Gerçek HTTP çıktısı, başarılı lab sonucu veya kullanıcı hesabı ilerlemesi kaydedilmedi. Kamu lab parolası dahil hiçbir credential notlara taşınmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/clickjacking/lab-prefilled-form-input)
