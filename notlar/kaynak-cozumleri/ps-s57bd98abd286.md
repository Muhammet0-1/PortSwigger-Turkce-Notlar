---
id: ps-s57bd98abd286
title: Oracle Labında Sürüm Bilgisinin Sonuç Kanalına Taşınması Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- PF07
- PF10
kaynaklar:
- https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-oracle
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

# Oracle Labında Sürüm Bilgisinin Sonuç Kanalına Taşınması Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-oracle) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Birleştirilen sonuçların kolon sayısı ve uyumlu türleri, ek verinin görünür ürün listesine taşınabilmesini belirler. Kaynak Oracle örneğinde sorgu biçiminin geçerli bir tablo kaynağına dayanmasını ayrıca vurgular. Bu labın sözdizimi koşulu ile bütün sürümlerin davranışı aynı iddia değildir; sürüm ifşası da motor üzerinde yönetici yetkisi anlamına gelmez.

## Kamu çözümünün açıklamalı akışı

1. Kaynak görünür kategori sonuçlarının ek veri taşıyabildiği bağlamı kurar; metnin kaynağı ile sunum alanı ayrıdır.
2. Yazılı çözüm iki sonuç kolonunun metin taşıyabildiğini bildirir. Bu bilgi kaynakta gözlenen biçimdir; bu görevde ölçülmüş bir kolon sayısı değildir.
3. Son açıklama veritabanının sürüm bilgisini bu sonuç biçimine bağlar. Sistem nesnesi ve SQL ifadesi verilmeden, işlevin ürün verisi dışındaki bilginin açığa çıkması olduğu belirtilir.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal kategori yanıtı ürün verisi göstermeli; sentetik sabit metnin yalnız istekten yansıması ile veritabanından gelen sürüm bilgisi ayrılmalıdır. Hata yerine gerçek sonuç alanının hangi veriyi taşıdığı değerlendirilir.

## Yanlış pozitif ve alternatif açıklamalar

Proxy veya web sunucusu banner’ı veritabanı sürümü değildir. Eski cache, hata sayfasındaki örnek metin ve istemci yansıması yanlış kaynak atfına yol açabilir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Kategori değerini parametre olarak bağla ve veritabanı hesabına yalnız gereken ürün verisi yetkisini ver. Sürüm bilgisini gizlemek yardımcı sertleştirmedir; sorgu yapısına dış girdinin karışması sürerse kök neden kalır.

## Yeniden test sınırı

Bu not canlı regresyon sonucu değildir. Sahte verili yerel bir test tasarımında normal işlevi, girdi/veri ayrımını ve ilgili gizlilik koşulunu ayrı doğrula; ayrıntılı hata veya zaman farkının kaybolması tek başına kök neden düzeltmesi sayılmaz.

## Alıştırmanın gerekçeli cevabı

Bir veritabanı ürün adının hata sayfasında görünmesi bu labın hedefini karşılar mı?

Hayır. Kart sürüm metninin gösterilmesini ister; genel hata ürünü, görünür sürüm sonucunu veya veri akışını tek başına kanıtlamaz.

## Tamamlanma ve araç koşulu

Ürün kategorisi filtresindeki SQL enjeksiyonu bağlamında Oracle veritabanının sürüm metninin uygulama yanıtında gösterilmesi istenir.

Bu not yalnız kamu kaynağını yorumlar; Burp, lab oturumu, veri çıkarma veya giriş işlemi yürütülmedi. Çalıştırılabilir SQL, istek şablonu, parola ve otomasyon verilmez. 

İlgili dersler: [PF07 - SQL Veritabanında Yapı Değer ve Yetkiyi Ayırmak](../temeller/ps-pf07.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kart, varsa Note/Hint ve yazılı Solution gövdesi okundu; kod ve gizli değer blokları redakte edildi. Kavramsal akış kaynak çözümünün gerekçesidir; kontrol, savunma ve alıştırma editoryal öğretim ekidir. Hint içindeki bağlı SQL cheat sheet bu partide ayrıca açılmadı; Oracle sözdizimi notu yalnız kaynağın lab bağlamıyla aktarılır. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (4) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-oracle)
