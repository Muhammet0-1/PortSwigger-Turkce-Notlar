---
id: ps-s7970b94eec3b
title: Yedek Dosyanın Kaynak Metnini Açığa Çıkarması Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A07-03
kaynaklar:
- https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-via-backup-files
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı; kaynak çözümü okundu, canlı lab
  doğrulanmadı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A07-03](../academy/ps-a07-03.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı; kaynak çözümü okundu, canlı lab doğrulanmadı  

# Yedek Dosyanın Kaynak Metnini Açığa Çıkarması Çözümü

## Kaynak ve uygulama ayrımı

**Spoiler:** Source code disclosure via backup files — APPRENTICE. [Resmî çözüm kaynağı](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-via-backup-files). Aşağıdaki akış kaynak temelli özgün anlatımdır; burada canlı istek gönderildiğine veya labın tamamlandığına dair kayıt yoktur. Kullanıcı ve hesap durumu bilinmiyor.

## Hipotez ve açıklamalı çözüm

1. Tahsisli labın /robots.txt içeriğindeki /backup ipucunu incele.
2. /backup altındaki ProductTemplate.java.bak dosyasını aç; metnin kaynak kodu olarak servis edildiğini ayır.
3. Bağlantı yapılandırmasındaki sabit veritabanı parolasını labın çözüm alanında kullan. Değer bu notta saklanmaz. Resmî çözümde alternatif content discovery vardır; bu rehber doğrudan gözlenen ipucuyla ilerler.

## Temsilî inceleme parçası

~~~http
GET /backup/ProductTemplate.java.bak HTTP/1.1
Host: LAB_HOST
Accept: text/plain
~~~

Bu parça açıklama amaçlıdır, gerçek çıktı değildir. LAB_HOST/LAB_GIT_COPY yer tutucudur. Cookie, parola ve environment değeri eklenmedi. İlgili kaynak labı dışındaki sistemlerde bu örnek yetki sağlamaz.

## Neden bu gözlem anlamlı

robots dosyası adresi keşfedilebilir kılar; asıl veri sınırı, web server'ın geliştirme yedeğini public dosya gibi sunmasıdır. Kaynak dosyanın uzantısı değiştiği için çalıştırma yerine metin sunma yolu seçilmiş olabilir; kesin davranış lab yanıtından belirlenir.

## Başarısız denemeleri ayır

Soft404 sayfasını dosya içeriği sayma. .bak uzantısı her üründe açık demek değildir. Repeater'daki hedef ve path tam olmalı; redirect varsa yeni hedefin yetkisi ayrıca değerlendirilir. Burada hiçbir discovery oturumu başlatılmadı.

## Kök düzeltme ve yeniden test

Paketlemeyi izinli artifact listesiyle sınırla; geliştirme yedeklerini ve konfigürasyonu web root dışında tut. Public asset'lerin çalışması korunurken aynı yedek dosya yeniden erişilememeli. Gerçek sızmış credential yalnız dosyayı silmekle geçersiz olmaz.

## Alıştırmanın açıklamalı cevabı

Hayır. Listeleme keşfi kolaylaştırır; bilinen URL'de özel içeriğin okunması ayrı ve devam eden çıkıştır.

## Sınır ve ilişkiler

Bu kaynak çözümünün okunması yerel model testi veya tahsisli instance doğrulaması değildir. Etkiyi, response'a gelen ipucu ile gerçekten değişen yetki/iş sonucu olarak ayır. Ek exploit, gerçek hesap verisi veya daha geniş etki varsayılmaz. [Mekanizma dersi](../academy/ps-a07-03.md) · [Spoilersız rehbere dön](../lab-rehberleri/ps-l7970b94eec3b.md).

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-via-backup-files)
