---
id: ps-s9beedc52db94
title: Sonuç Kolonunda Metin Uyumu ve Görünürlük Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- PF07
- PF10
kaynaklar:
- https://portswigger.net/web-security/sql-injection/union-attacks/lab-find-column-containing-text
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF07](../temeller/ps-pf07.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Sonuç Kolonunda Metin Uyumu ve Görünürlük Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/sql-injection/union-attacks/lab-find-column-containing-text) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Eşit kolon sayısı birleşen sonuçların biçimini kurar; tür uyumu hangi alanın metin taşıyabildiğini belirler. Veritabanının kabul ettiği değer ayrıca renderer tarafından gösterilmelidir. Bu nedenle kaynakta verilen rastgele işaret, veri kaynağı ile sunum yerini ilişkilendiren bir kanıt aracıdır; yalnız HTML içinde bulunması yeterli değildir.

## Kamu çözümünün açıklamalı akışı

1. Kamu çözümü üç kolonlu bir sonuç biçimi bildirmektedir. Bu bilgi çözüm notundadır; kademeli rehberde doğru sayı önceden verilmez.
2. Kaynak, biçim uyumu ile metin türü uyumunu ayrı sorunlar olarak ele alır. Bir alanın metne uygun olmaması, diğer alanların da uygunsuz olduğu anlamına gelmez.
3. Kaynak son koşulu rastgele işaretin ek satırda görünmesidir. Bu not kolon deneme dizisi üretmez; tip kabulü ve gerçek sonuç görünürlüğünün niçin birlikte gerektiğini açıklar.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Sentetik bir sonuç şemasında metin alanı normal işareti taşımalı; sayı alanındaki tip hatası ise yalnız o alanın sözleşmesini göstermelidir. Arama kutusunda veya hata metninde yansıyan işaret sonuç satırı olarak sayılmaz.

## Yanlış pozitif ve alternatif açıklamalar

İşaretin URL’de, sayfa başlığında veya genel hata mesajında yansıması yanlış başarı izlenimi verebilir. Önceden cache’lenmiş aynı işaret de yeni sonuç kanıtı değildir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Kategori girdisini bağlı değer yap. Sonuç türlerini ve gösterim şemasını doğrula; bu doğrulama dış girdinin SQL yapısı olmasını engelleyen bağlamanın yerine geçmez.

## Yeniden test sınırı

Bu not canlı regresyon sonucu değildir. Sahte verili yerel bir test tasarımında normal işlevi, girdi/veri ayrımını ve ilgili gizlilik koşulunu ayrı doğrula; ayrıntılı hata veya zaman farkının kaybolması tek başına kök neden düzeltmesi sayılmaz.

## Alıştırmanın gerekçeli cevabı

Rastgele işaret hata mesajında görünüyor ama ürün listesinde yok; neyi biliyorsun?

Bir yansıma veya tanılama kanalı bulunduğunu biliyorsun. Metin uyumlu sonuç kolonunda ek satır oluştuğunu henüz bilmiyorsun.

## Tamamlanma ve araç koşulu

Kategori filtresi bağlamında metin verisiyle uyumlu sonuç kolonunun bulunması ve labın verdiği rastgele değeri içeren ek bir satırın sorgu sonucunda gösterilmesi istenir. Rastgele değer bu notta saklanmaz.

Bu not yalnız kamu kaynağını yorumlar; Burp, lab oturumu, veri çıkarma veya giriş işlemi yürütülmedi. Çalıştırılabilir SQL, istek şablonu, parola ve otomasyon verilmez. 

İlgili dersler: [PF07 - SQL Veritabanında Yapı Değer ve Yetkiyi Ayırmak](../temeller/ps-pf07.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kart, varsa Note/Hint ve yazılı Solution gövdesi okundu; kod ve gizli değer blokları redakte edildi. Kavramsal akış kaynak çözümünün gerekçesidir; kontrol, savunma ve alıştırma editoryal öğretim ekidir.  Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/sql-injection/union-attacks/lab-find-column-containing-text)
