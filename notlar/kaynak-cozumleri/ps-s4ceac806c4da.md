---
id: ps-s4ceac806c4da
title: SVG Yüklemesinde XML Ayrıştırıcı Sınırı Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A11-04
- A08-01
- A08-03
- PF01A
kaynaklar:
- https://portswigger.net/web-security/xxe/lab-xxe-via-file-upload
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab/XML/dosya/ağ/OAST
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A11-04](../academy/ps-a11-04.md), [A08-01](../academy/ps-a08-01.md), [A08-03](../academy/ps-a08-03.md), [PF01A](../temeller/ps-pf01a.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab/XML/dosya/ağ/OAST yok  

# SVG Yüklemesinde XML Ayrıştırıcı Sınırı Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/xxe/lab-xxe-via-file-upload) bu açıklamanın kaynağıdır. **PRACTITIONER** seviyesindeki labın açıklaması, `Solution` ve varsa `Note`/`Hint` gövdesi okundu; canlı lab başlatılmadı. İngilizce başlık alias olarak korundu. Exact payload, sistem yolu, adres, credential, geçici değer ve OAST alanı kasaya alınmadı.

## Mekanizma ve korunacak ilişki

Uygulama avatarı yalnız dosya olarak saklamaz; Batik ile SVG/XML içeriğini işler. Parser dış entity çözümlemesini açık tutarsa yerel metin SVG text düğümüne taşınır ve işlenmiş avatar görüntüsünde görünür olabilir. Kök neden, yükleme yüzeyinin tehlikeli XML parser özelliğiyle arka uçta işlenmesidir.

## Kamu çözümünün açıklamalı akışı

1. Kamu çözümü kaynakta belirtilen boyut ve text düğümü içeren bir SVG tasarlar; exact dosya burada bulunmaz.

2. SVG, yorum avatarı olarak yüklenir ve uygulamanın görüntü işleme hattından geçer.

3. Yorum yeniden görüntülendiğinde kaynakta istenen hostname metni işlenmiş avatarda aranır.

4. Kaynak çözüm değeri Submit solution alanına verir; bu görev yükleme, görüntüleme veya gönderim yapmadı.

Akış kaynak mekanizmasını öğretir; çalıştırılmış bir XML payloadı, dosya okuma, upload, callback, tarama veya kullanıcı işlemi değildir. Tam DTD/XML ifadesi ve kaynağa özgü geçici değerler kopyalanmaz.

## Pozitif kontrol ret kontrolü ve alternatifler

Geçerli zararsız SVG işlem hattı pozitif kontroldür. External entity kapalı aynı SVG, raster biçim ve yalnız literal entity metni negatif/ayırıcı kontrollerdir. Yükleme HTTP başarısı dosyanın işlendiğini veya veri sızdığını kanıtlamaz; dönüştürülmüş çıktı ve kaynak bağlamı gerekir.

Normal işlev, parser özelliğinin gerçekten çağrılması, dış kaynağın çözülmesi, değerin uygulama çıktısına taşınması ve labın tamamlanması ayrı kanıtlardır. Tek hata metni, literal XML etiketi veya korelasyonsuz ağ olayı bütün zinciri kanıtlamaz.

## Düzeltme ve tekrar sınama

Gerekli değilse SVG/XML kabulünü kaldır. Gerekliyse Batik/parser sürümünde DTD ve external entity erişimini kapat, güvenli factory seçeneklerini doğrula, işleme sürecini ağ/dosya erişimi kısıtlı sandbox ve düşük yetkiyle çalıştır. Güvenli çıktı biçimine yeniden kodla ve orijinal aktif içeriği doğrudan sunma.

Düzeltme normal iş akışını korurken gereksiz parser yetkilerini fail-closed kapatmalı; parser sürümüne özgü ayarlar fixture ve regresyon testleriyle doğrulanmalıdır. Kâğıt üzerindeki model gerçek resolver, XML kütüphanesi, Burp veya Academy sonucu değildir.

## Alıştırmanın gerekçeli cevabı

Dosyanın kabul/saklama sonucu, Batik veya başka parserın gerçekten çağrılması, entity/DTD özelliğinin değerlendirilmesi ve işlenmiş çıktının doğru kullanıcı/yorum bağlamında yayınlanması ayrı incelenir. 200 yalnız ilk aşamalardan birini gösterebilir.

## Tamamlanma ve araç koşulu

Kamu labı, yorum avatarı olarak yüklenen SVG’nin kaynak senaryosundaki Apache Batik işlem hattında XML olarak ayrıştırılmasıyla sunucu hostname değerini işlenmiş görselde göstermeyi öğretir. Exact SVG/payload ve geçici hostname saklanmadı; dosya yüklenmedi.

Kaynak tarayıcıyla yorum/avatar akışını kullanır; Burp edition gereksinimi söylemez. Exact SVG, hostname veya gerçek yükleme bu görevde yoktur.

İlgili dersler: [A11-04 - Gizli XML Yüzeyi XInclude Yükleme ve Güvenli Ayrıştırma](../academy/ps-a11-04.md) · [A08-01 - Dosya Yüklemede Kabul Saklama ve Çalıştırma Kararlarını Ayırmak](../academy/ps-a08-01.md) · [A08-03 - Dosya İçeriği Ayrıştırıcı ve Tarayıcı Bağlamını Ayırmak](../academy/ps-a08-03.md) · [PF01A - Form JSON XML ve Multipart Gövdelerini Karşılaştırmak](../temeller/ps-pf01a.md)

## Medya ve promosyon okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Lab başlatma, login, XML/DTD çalıştırma, gerçek dosya okuma, upload, iç adres isteği, Collaborator polling, payload veya tarama yapılmadı. Kullanıcının öğrenmesi ve Academy hesabı bilinmiyor. 4 community başlığına bağlı medya okunmadı/izlenmedi; 1 promosyon başlığı öğretim kapsamı dışında bırakıldı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/xxe/lab-xxe-via-file-upload)
