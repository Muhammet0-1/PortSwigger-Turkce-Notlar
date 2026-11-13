---
id: ps-s7cbfb3b13230
title: Kara Liste Filtresinde Temsil ve Decode Sırasını İzlemek Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A10-02
- PF02
kaynaklar:
- https://portswigger.net/web-security/ssrf/lab-ssrf-with-blacklist-filter
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab/ağ isteği yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A10-02](../academy/ps-a10-02.md), [PF02](../temeller/ps-pf02.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab/ağ isteği yok  

# Kara Liste Filtresinde Temsil ve Decode Sırasını İzlemek Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/ssrf/lab-ssrf-with-blacklist-filter) bu açıklamanın kaynağıdır. **PRACTITIONER** seviyesindeki labın HTML açıklaması, varsa Note ve Solution gövdesi okundu; canlı lab başlatılmadı. İngilizce başlık alias olarak korundu. Kaynaktaki kesin adres, kullanıcı, payload ve OAST alanı kasaya alınmadı.

## Mekanizma ve korunacak ilişki

Kara liste bilinen birkaç metin biçimini engeller; URL istemcisi aynı hedefi başka bir temsil olarak yorumlayabilir. İkinci kontrol yönetim yolundaki alt dizeyi arar, fakat filtre ve tüketici farklı decode sayıları uyguladığında etkili yol değişebilir. Açık, iki yorumlayıcının aynı metni farklı aşamalarda değerlendirmesidir; belirli temsil bütün runtime'larda çalışmaz.

## Kamu çözümünün açıklamalı akışı

1. Kamu çözümü normal stok isteğini Repeater'a taşır ve açık loopback hedefinin engellendiğini gözlemler.

2. Kaynak, aynı hedefin lab parser'ında eşdeğer olan alternatif sayısal yazımıyla host filtresini karşılaştırır; kesin değer burada verilmez.

3. Yönetim yolu eklenince ikinci blok devreye girer. Kaynak belirli bir karakteri birden çok URL-encoding aşamasıyla temsil ederek filtre/tüketici sırasını kullanır.

4. Yönetim arayüzü üzerinden atanmış test kullanıcısı silinince kaynak tamamlanır; bu çalışma isteği uygulamadı.

Akış kaynak mekanizmasını öğretir; çalıştırılmış bir exploit, scan, callback veya kullanıcı işlemi değildir. Tam payload, hedef aralığı ve otomasyon ayarı kopyalanmaz.

## Pozitif kontrol ret kontrolü ve alternatifler

Doğru düzeltmede farklı IP temsilleri aynı bağlantı politikasına kanonikleşir; fakat kanonikleştirme tek başına izin değildir. Ham/decoded/parsed/connected değerler test fixture'ında karşılaştırılır. Bir ret mesajı dosya/işlem etkisinin olmadığını kanıtlamaz; bağlantı logu ve son durum denetlenir. Normal stok hedefi pozitif kontrol olarak korunur.

Yalnız farklı status satırını veya OAST callback'i seçmek kanıtı bozar. Normal işlev, yasak hedefin reddi, ret sonrasında worker/sonuç oluşmaması ve labın gerçek tamamlanma koşulu ayrı kaydedilir. Ağ veya parser hatası, hedef yetkisini otomatik kanıtlamaz.

## Düzeltme ve tekrar sınama

Kara liste yerine iş gereksinimine dayalı allowlist ve bağlantı katmanı adres sınıfı politikası kullan. Tek parser/decode sözleşmesi uygula; belirsiz, userinfo/fragment içeren veya gereksiz biçimleri reddet. Kullanılan her bağlantı IP'sini doğrula; redirect/retry'da kararı yenile. İç servisler ayrıca authorization uygulasın.

Düzeltme aynı iş invariantını normal ve ret kontrolleriyle korumalıdır. Her şeyi engellemek işlevsel başarı değildir. Yerel kâğıt modelleri gerçek resolver, proxy, HTTP istemcisi, Burp veya Academy labı sonucuna dönüşmez.

## Alıştırmanın gerekçeli cevabı

Tablo `ham`, `ilk decode`, `URL bileşenleri`, `host kanonik biçimi`, `path kanonik biçimi`, `bağlantı IP/port`, `karar` alanlarını taşır. Aynı işlev iki kez decode ediyorsa bu açıkça görünür. Güvenli sonuç belirli kötü dizeleri aramak değil, yalnız izinli ürün hedefini aynı tüketici semantiğinde bağlamaktır.

## Tamamlanma ve araç koşulu

Kamu labı, stok URL'sindeki loopback hedef ve yönetim yolu için iki zayıf kara liste kontrolünün farklı temsil/decode aşamalarıyla aşılmasını ve atanmış test kullanıcısının silinmesini ister. Kesin gösterimler ve kodlanmış payload kasaya kopyalanmaz.

Kaynak Repeater kullanır; kesin payloadlar kopyalanmadı, parser/runtime çalıştırılmadı ve edition gereksinimi belirtilmiyor.

İlgili dersler: [A10-02 - URL Kararını Parser Redirect ve DNS Adımlarına Bağlamak](../academy/ps-a10-02.md) · [PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md)

## Araç medya ve okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Lab başlatma, login, hedef taraması, iç adres isteği, Collaborator, payload, kullanıcı silme veya DNS/HTTP otomasyonu yapılmadı. Kullanıcının öğrenmesi ve Academy hesabı bilinmiyor. 3 community video keşfedildi ama izlenmedi; promosyon başlığı öğretim kanıtı sayılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/ssrf/lab-ssrf-with-blacklist-filter)
