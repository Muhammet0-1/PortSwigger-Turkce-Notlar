---
id: ps-sbfa5cced909f
title: CSRF Token ile Korunan Gerçek Formun Tıklama Bağlamı Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A18-01
kaynaklar:
- https://portswigger.net/web-security/clickjacking/lab-basic-csrf-protected
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı; kaynak çözümü okundu, canlı lab
  doğrulanmadı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A18-01](../academy/ps-a18-01.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı; kaynak çözümü okundu, canlı lab doğrulanmadı  

# CSRF Token ile Korunan Gerçek Formun Tıklama Bağlamı Çözümü

## Çözüm sınırı

Bu not ayrı çözüm alanıdır. [Resmî lab](https://portswigger.net/web-security/clickjacking/lab-basic-csrf-protected) açıklaması ve Solution bölümü okunarak yazıldı; canlı instance üzerinde uygulanmadı. [Önce spoilersız rehber](../lab-rehberleri/ps-lbfa5cced909f.md).

## Kaynak akışı ve gerekçesi

1. Kaynak labın /my-account belgesini iframe hedefi yapar; hesap silme kontrolünü üst katman olarak yerleştirilen gerçek belge taşır.
2. Resmî çözüm hizalama sırasında frame'i kısmen görünür tutar; viewport ve düğme konumuna göre boyut/üst/sol değerleri ayarlanır. Kullanıcıya gösterilen açıklama daha sonra Click me olur.
3. Labın kendi exploit server'ındaki Store/View adımları taslağı inceler; Deliver exploit to victim eğitim aktörüne sunar. Kaynağın hedefi sentetik hesabın silinmesidir. Kendi hesabının silme düğmesine hizalama sırasında basmak labı bozabilir; kaynak bunu özellikle belirtir. Burada bu adımlar yapılmadı.

## Temsilî parça ve kullanım bağlamı

~~~html
<!-- Açıklama amaçlı özgün iskelet; değerler labda ölçülür. -->
<style>
  .label { position: absolute; top: VAR_TOP; left: VAR_LEFT; }
  iframe { position: relative; width: VAR_WIDTH; height: VAR_HEIGHT;
           opacity: VAR_OPACITY; z-index: 2; }
</style>
<div class="label">Click me</div>
<iframe src="https://LAB_HOST/my-account" title="Eğitim çerçevesi"></iframe>
~~~

Bu parça çalıştırılmış PoC değildir. LAB_HOST ve ölçü adları yer tutucudur; kendi tahsisli lab bağlamında gerçek ölçümle belirlenir. Koordinatlar sürüm, ekran ve oturuma göre değişir. [Temel katman iskeleti](ps-sbfa5cced909f.md) ortak hiza yapısını gösterir. Bu parçayı görmek browser davranışının doğrulandığı anlamına gelmez.

## Neden çalışabilir ve neyi kanıtlamaz

Token, gerçek sayfanın normal form akışında kalabilir. Burada karşılaştırılan özellik, isteğin token taşıması değil, kullanıcının gördüğü açıklama ile kabul edilen işlem arasındaki bağdır.

## Başarısızlıkları ayır

Frame login sayfasını gösteriyorsa geometri hesabın işlevini doğrulamaz. Kendi hesabını silmek sonraki denemeleri bozabilir. Ekran ve hesap koşulları değiştiğinde eski koordinatları başarı kanıtı olarak taşıma.

## Düzeltme ve yeniden test

Hesap belgesinin izinli gömme politikasını daralt; kritik eylemin kullanıcıya gösterdiği bağlamı güçlendir. Aynı normal işlemin izinli akışta çalışması ve izinsiz üst belgede sunulamaması ayrı retest satırlarıdır.

## Alıştırmanın cevabı

Kullanıcının doğru işlem bağlamını gördüğünü veya gömmenin engellendiğini kanıtlamaz.

[Mekanizma dersi](../academy/ps-a18-01.md) · [Gömme politikası](../academy/ps-a18-03.md)

**Durum:** Kaynak temelli anlatım hazırlandı. Gerçek HTTP çıktısı, başarılı lab sonucu veya kullanıcı hesabı ilerlemesi kaydedilmedi. Kamu lab parolası dahil hiçbir credential notlara taşınmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/clickjacking/lab-basic-csrf-protected)
