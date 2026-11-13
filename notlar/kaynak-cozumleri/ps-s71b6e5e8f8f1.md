---
id: ps-s71b6e5e8f8f1
title: İki Ekranlı İşlemde Tıklama Sırası ve Son Durum Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A18-02
kaynaklar:
- https://portswigger.net/web-security/clickjacking/lab-multistep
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

# İki Ekranlı İşlemde Tıklama Sırası ve Son Durum Çözümü

## Çözüm sınırı

Bu not ayrı çözüm alanıdır. [Resmî lab](https://portswigger.net/web-security/clickjacking/lab-multistep) açıklaması ve Solution bölümü okunarak yazıldı; canlı instance üzerinde uygulanmadı. [Önce spoilersız rehber](../lab-rehberleri/ps-l71b6e5e8f8f1.md).

## Kaynak akışı ve gerekçesi

1. Kaynak, /my-account içindeki Delete account kontrolü ve sonraki onay sayfasındaki Yes kontrolü için iki ayrı decoy öğe kullanır.
2. İlk öğe birinci ekranın, ikinci öğe onay ekranının gerçek düğmesine göre hizalanır. Kaynak çözüm ilk tıklamayla ikinci ekranı açıp ikinci hizayı ayrıca inceler.
3. Final açıklamalar Click me first ve Click me next olur; Store/Deliver eğitim akışının iki tıklamasını tetikler. Labın hedefi sentetik hesabın silinmesidir. Burada hesap açılmadı veya silinmedi.

## Temsilî parça ve kullanım bağlamı

~~~html
<!-- Aynı frame üzerinde iki ayrı yerleşim; ölçümler yer tutucudur. -->
<div class="first" style="position:absolute;top:TOP_1;left:LEFT_1">Click me first</div>
<div class="next" style="position:absolute;top:TOP_2;left:LEFT_2">Click me next</div>
~~~

Bu parça çalıştırılmış PoC değildir. LAB_HOST ve ölçü adları yer tutucudur; kendi tahsisli lab bağlamında gerçek ölçümle belirlenir. Koordinatlar sürüm, ekran ve oturuma göre değişir. [Temel katman iskeleti](ps-sbfa5cced909f.md) ortak hiza yapısını gösterir. Bu parçayı görmek browser davranışının doğrulandığı anlamına gelmez.

## Neden çalışabilir ve neyi kanıtlamaz

İkinci düğme bağımsız güvenilir bağlam oluşturmak zorunda değildir. Aynı gömülü akışta yanlış bağlamla sunulabiliyorsa iki sıradan tıklama, tek tıklama kusurunun devamı olabilir. Buna karşılık ilk ekran geçişini gözlemek kalıcı silme etkisi değildir.

## Başarısızlıkları ayır

İlk kontrolü ikinci kez tıklamak yeni ekranda farklı yere düşebilir. Onay sayfasının kaydırması, metin boyutu ve gecikmeli yerleşimi koordinatı değiştirir. Sonuç durumunu ara ekranla eşitleme; iptal ve reset koşulları tekrar üretimi etkiler.

## Düzeltme ve yeniden test

Gömme politikasını her ilgili belgeye uygula; kritik onayın gerçekten doğru işlem bağlamını taşımasını sağla. Testte normal onay, iptal, ilk adımda durma ve izinsiz embedding durumlarını ayrı tut.

## Alıştırmanın cevabı

Yalnız ilk durum geçişi. İki adımlı işlemin tamamlandığı veya silme etkisi gösterildiği iddiası desteklenmez.

[Mekanizma dersi](../academy/ps-a18-02.md) · [Gömme politikası](../academy/ps-a18-03.md)

**Durum:** Kaynak temelli anlatım hazırlandı. Gerçek HTTP çıktısı, başarılı lab sonucu veya kullanıcı hesabı ilerlemesi kaydedilmedi. Kamu lab parolası dahil hiçbir credential notlara taşınmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/clickjacking/lab-multistep)
