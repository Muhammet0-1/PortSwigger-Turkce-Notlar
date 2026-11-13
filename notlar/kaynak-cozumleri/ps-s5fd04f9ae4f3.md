---
id: ps-s5fd04f9ae4f3
title: Ürün Sonucundan Hesap Tablosuna Yetki Sınırı Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- PF07
- PF10
- PF03
kaynaklar:
- https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-data-from-other-tables
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF07](../temeller/ps-pf07.md), [PF10](../temeller/ps-pf10.md), [PF03](../temeller/ps-pf03.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Ürün Sonucundan Hesap Tablosuna Yetki Sınırı Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-data-from-other-tables) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Kart hesap tablosunun ve alanlarının varlığını baştan verir; bu bilgi yetkisiz şema keşfi yapıldığını göstermez. Asıl sınır ürün sorgusu için kullanılan erişimin başka tablodaki kimlik verisini görünür kılabilmesidir. Sonuç biçiminin uyumu taşımayı mümkün kılar; en az yetki eksikliği ise erişilebilir verinin kapsamını büyütür.

## Kamu çözümünün açıklamalı akışı

1. Kaynak iki metin uyumlu kolonun bulunduğunu bildirir; ürün yanıtı ek verinin sunum kanalıdır.
2. Çözümde önceden bilinen hesap tablosunun verisi ürün sonuçlarıyla aynı yanıt yoluna taşınır. Tablo keşfi ile içerik ifşası bu labda aynı aşama değildir.
3. Kaynak yanıtta kullanıcı adı ve parola verisi bulunduğunu kontrol eder; kart ayrıca belirtilen yönetici oturumunu ister. Bu not bu iki etkiyi ayırır, SQL veya giriş talimatı üretmez.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Sahte ürün ve hesap tabloları için ürün rolünün normal sorguyu çalıştırabilmesi, hesap verisini okuyamaması ayrı kontrollerdir. İfşa edilmiş gibi görünen veri ile gerçek oturum aktörü farklı kanıt alanlarında tutulur.

## Yanlış pozitif ve alternatif açıklamalar

Dokümantasyondaki örnek hesap, maskeli değer, devre dışı hesap veya test verisi kullanılabilir credential değildir. Veri görüntüsü kaynakta istenen oturum son koşulunu otomatik tamamlamaz.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Bağlı sorgu değerleri kullan; ürün işlevini kimlik verisinden ayrı veritabanı yetkisiyle çalıştır. Parolaları geri alınabilir metin olarak saklama. Yanıt şemasındaki gereksiz alanları kaldırmak ek savunmadır.

## Yeniden test sınırı

Bu not canlı regresyon sonucu değildir. Sahte verili yerel bir test tasarımında normal işlevi, girdi/veri ayrımını ve ilgili gizlilik koşulunu ayrı doğrula; ayrıntılı hata veya zaman farkının kaybolması tek başına kök neden düzeltmesi sayılmaz.

## Alıştırmanın gerekçeli cevabı

Kartın tablo adlarını baştan vermesi hangi başarı iddiasını sınırlar?

Şemanın bağımsız keşfedildiği söylenemez. Öğretilen etki, bilinen farklı veri alanına sorgu yapısı üzerinden erişimin açılması ve ayrı kimlik sonucudur.

## Tamamlanma ve araç koşulu

Kategori filtresi üzerinden tüm kullanıcı adı ve parola kayıtlarının alınması ve bu bilgilerle belirtilen yönetici hesabında oturum açılması kaynak labın hedefidir. Kayıt değerleri nota alınmaz.

Bu not yalnız kamu kaynağını yorumlar; Burp, lab oturumu, veri çıkarma veya giriş işlemi yürütülmedi. Çalıştırılabilir SQL, istek şablonu, parola ve otomasyon verilmez. 

İlgili dersler: [PF07 - SQL Veritabanında Yapı Değer ve Yetkiyi Ayırmak](../temeller/ps-pf07.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md) · [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md)

## Kaynak okuma sınırı

Kart, varsa Note/Hint ve yazılı Solution gövdesi okundu; kod ve gizli değer blokları redakte edildi. Kavramsal akış kaynak çözümünün gerekçesidir; kontrol, savunma ve alıştırma editoryal öğretim ekidir.  Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (4) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-data-from-other-tables)
