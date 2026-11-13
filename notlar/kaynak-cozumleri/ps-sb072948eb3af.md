---
id: ps-sb072948eb3af
title: Tıklama Olayından DOM Yorumlamasına Giden Zincir Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A18-02
kaynaklar:
- https://portswigger.net/web-security/clickjacking/lab-exploiting-to-trigger-dom-based-xss
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı; kaynak çözümü okundu, canlı lab
  doğrulanmadı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A18-02](../academy/ps-a18-02.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı; kaynak çözümü okundu, canlı lab doğrulanmadı  

# Tıklama Olayından DOM Yorumlamasına Giden Zincir Çözümü

## Çözüm sınırı

Bu not ayrı çözüm alanıdır. [Resmî lab](https://portswigger.net/web-security/clickjacking/lab-exploiting-to-trigger-dom-based-xss) açıklaması ve Solution bölümü okunarak yazıldı; canlı instance üzerinde uygulanmadı. [Önce spoilersız rehber](../lab-rehberleri/ps-lb072948eb3af.md).

## Kaynak akışı ve gerekçesi

1. Kaynak lab, /feedback sayfasının name/email/subject/message parametrelerini ve #feedbackResult fragment'ini kullanır; form gönderimi DOM akışını tetikler.
2. Kaynak çözüm name alanında print() çağıran bir img hata olayı örneği kullanır; Submit feedback kontrolü üst üste yerleşimde hizalanır. Buradaki amaç labın istediği print dialog göstergesidir.
3. Resmî çözüm önce View exploit üzerinde dialog'u kontrol eder, sonra Click me metniyle Store/Deliver akışına geçer. Bu not hiçbir dialog açmadı veya script çalıştırmadı.

## Temsilî parça ve kullanım bağlamı

~~~html
<!-- Yalnız kaynak labın zararsız print göstergesi; yürütülmedi. -->
<img src="1" onerror="print()">
<!-- URL'nin name değeri ve HTML attribute'u ayrı encoding bağlamlarıdır. -->
~~~

Bu parça çalıştırılmış PoC değildir. LAB_HOST ve ölçü adları yer tutucudur; kendi tahsisli lab bağlamında gerçek ölçümle belirlenir. Koordinatlar sürüm, ekran ve oturuma göre değişir. [Temel katman iskeleti](ps-sbfa5cced909f.md) ortak hiza yapısını gösterir. Bu parçayı görmek browser davranışının doğrulandığı anlamına gelmez.

## Neden çalışabilir ve neyi kanıtlamaz

Tıklama tetikleyicidir; yorumlama hatasının nedeni girdinin uygun olmayan DOM bağlamına aktarılmasıdır. Aynı akış textContent ile yalnız metin üretiyorsa görsel tıklama tek başına script yürütmeye dönüşmez. Print dialog lab göstergesidir; veri okuma veya hesap ele geçirme kanıtı değildir.

## Başarısızlıkları ayır

URL encoding ile HTML attribute encoding'ini bir kez yapılacak ortak işlem sanma. Fragment HTTP request target'a gönderilmez; tarayıcı bağlamında yorumlanabilir. Yalnız element görmek print() çalıştığını kanıtlamaz; popup/modal politikası ve gerçek olay akışı farklı gözlemlerdir.

## Düzeltme ve yeniden test

Girdiyi text sink'ine taşı veya gerçekten HTML gerekiyorsa uygun sanitization uygula; gömme politikasını ayrıca düzelt. İki kusur için ayrı retest: normal geri bildirim çalışmalı, girdi kod olmamalı ve izinsiz sunum bağlamı engellenmelidir.

## Alıştırmanın cevabı

DOM veri/kod sınırı kusuru. Birleştirilmiş yolun kesilmesi zincirdeki her bileşeni düzeltmiş olmak değildir.

[Mekanizma dersi](../academy/ps-a18-02.md) · [Gömme politikası](../academy/ps-a18-03.md)

**Durum:** Kaynak temelli anlatım hazırlandı. Gerçek HTTP çıktısı, başarılı lab sonucu veya kullanıcı hesabı ilerlemesi kaydedilmedi. Kamu lab parolası dahil hiçbir credential notlara taşınmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/clickjacking/lab-exploiting-to-trigger-dom-based-xss)
