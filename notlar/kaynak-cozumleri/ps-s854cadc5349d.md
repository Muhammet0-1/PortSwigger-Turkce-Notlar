---
id: ps-s854cadc5349d
title: Harici DTD ile Blind XXE Veri Aktarımı Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A11-03
- PF04
- B30
- B31
kaynaklar:
- https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-exfiltration
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab/XML/dosya/ağ/OAST
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A11-03](../academy/ps-a11-03.md), [PF04](../temeller/ps-pf04.md), [B30](../burp/ps-b30.md), [B31](../burp/ps-b31.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab/XML/dosya/ağ/OAST yok  

# Harici DTD ile Blind XXE Veri Aktarımı Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-exfiltration) bu açıklamanın kaynağıdır. **PRACTITIONER** seviyesindeki labın açıklaması, `Solution` ve varsa `Note`/`Hint` gövdesi okundu; canlı lab başlatılmadı. İngilizce başlık alias olarak korundu. Exact payload, sistem yolu, adres, credential, geçici değer ve OAST alanı kasaya alınmadı.

## Mekanizma ve korunacak ilişki

Uygulama sonucu yansıtmasa da harici DTD içinde yerel kaynak bir parameter entityye yüklenir. İkinci bir entity, bu değeri kontrollü OAST URL’sinin parçasına yerleştiren dinamik tanımı oluşturur. Parser DTD’yi ve zinciri değerlendirince değer ağ isteğiyle taşınabilir. Başarı parser, URI ve karakter/encoding davranışına bağlıdır.

## Kamu çözümünün açıklamalı akışı

1. Kamu çözümü Professional Collaborator’dan benzersiz işaret alır; bu görev gerçek işaret üretmedi.

2. Harici DTD, kaynakta belirtilen kısa sistem değerini okuyup kontrollü isteğe bağlayan entity zinciriyle exploit sunucusuna kaydedilir; exact içerik kopyalanmaz.

3. Stok XML’i DTD URL’sine işaret eden parameter entity ile ilişkilendirilir.

4. Collaborator HTTP olayındaki veri bileşeni kaynak tamamlanma kanıtıdır; bu çalışma olayı poll etmedi.

Akış kaynak mekanizmasını öğretir; çalıştırılmış bir XML payloadı, dosya okuma, upload, callback, tarama veya kullanıcı işlemi değildir. Tam DTD/XML ifadesi ve kaynağa özgü geçici değerler kopyalanmaz.

## Pozitif kontrol ret kontrolü ve alternatifler

Önce yalnız DTD fetch olayını, sonra değer taşıyan ikinci olayı ayır. DNS olayı veri içeriği değildir. Benzersiz işaret ve source-request korelasyonu gerekir. URL karakter kısıtları, proxy/truncation ve parser URI uygulaması yanlış negatif üretebilir. Kaynak değeri kısa sentetik lab verisiyle sınırlıdır.

Normal işlev, parser özelliğinin gerçekten çağrılması, dış kaynağın çözülmesi, değerin uygulama çıktısına taşınması ve labın tamamlanması ayrı kanıtlardır. Tek hata metni, literal XML etiketi veya korelasyonsuz ağ olayı bütün zinciri kanıtlamaz.

## Düzeltme ve tekrar sınama

External DTD ve parameter entity çözümlemesini kapat; parser/fetcher egress erişimini yalnız gerekli servislere sınırla. Hassas dosya izinlerini düşük yetkili süreçle daralt. OAST engeli kök nedeni tek başına kapatmaz; parser özelliğinin fail-closed konfigürasyonu ve regresyon testi gerekir.

Düzeltme normal iş akışını korurken gereksiz parser yetkilerini fail-closed kapatmalı; parser sürümüne özgü ayarlar fixture ve regresyon testleriyle doğrulanmalıdır. Kâğıt üzerindeki model gerçek resolver, XML kütüphanesi, Burp veya Academy sonucu değildir.

## Alıştırmanın gerekçeli cevabı

Parserın harici DTD URL’sine erişebildiği doğrulandı. Yerel kaynağın okunduğu, dinamik entitynin değerlendirildiği veya değerin ikinci isteğe taşındığı kanıtlanmadı; zincirin sonraki aşamaları ayrı sinyal ister.

## Tamamlanma ve araç koşulu

Kamu labı, Academy exploit sunucusunda barındırılan harici DTD ile kaynakta belirtilen kısa sistem değerini kontrollü Collaborator isteğine taşıma zincirini öğretir. Gerçek DTD URL’si, Collaborator alt alanı ve okunan geçici değer saklanmadı; hiçbir callback üretilmedi.

Kaynak Burp Suite Professional, Academy exploit server ve varsayılan public Collaborator kullanır. Bu görev bunların hiçbirini çalıştırmadı ve geçici URL/değer saklamadı.

İlgili dersler: [A11-03 - Kör XXE OAST Hata Kanalı ve DTD Sınırları](../academy/ps-a11-03.md) · [PF04 - DNS TLS Proxy ve Cache Sınırlarını İzlemek](../temeller/ps-pf04.md) · [B30 - Collaborator etkileşimini güvenlik etkisinden ayırmak](../burp/ps-b30.md) · [B31 - Collaborator polling kayıt ve negatif sonuç kontrolleri](../burp/ps-b31.md)

## Medya ve promosyon okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Lab başlatma, login, XML/DTD çalıştırma, gerçek dosya okuma, upload, iç adres isteği, Collaborator polling, payload veya tarama yapılmadı. Kullanıcının öğrenmesi ve Academy hesabı bilinmiyor. 3 community başlığına bağlı medya okunmadı/izlenmedi; 1 promosyon başlığı öğretim kapsamı dışında bırakıldı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-exfiltration)
