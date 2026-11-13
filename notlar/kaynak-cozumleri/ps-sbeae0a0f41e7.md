---
id: ps-sbeae0a0f41e7
title: Tek Metin Alanında Çoklu Verinin Gizlilik Etkisi Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- PF07
- PF10
- PF03
kaynaklar:
- https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-multiple-values-in-single-column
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

# Tek Metin Alanında Çoklu Verinin Gizlilik Etkisi Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-multiple-values-in-single-column) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Bir sonuç alanı birden fazla mantıksal değerin metinsel temsilini taşıyabilir. Kaynak bu nedenle az sayıda metin alanının gizlilik sınırı olmadığını gösterir. Değerlerin aynı satıra ait oluşu ve birbirinden ayrılabilirliği, veri türü uyumundan farklı bir temsil problemidir.

## Kamu çözümünün açıklamalı akışı

1. Kamu çözümü iki sonuç kolonu bulunduğunu, bunlardan yalnız birinin metin taşıdığını bildirir. Bu kısıt hassas bilgiye erişimi kendiliğinden ortadan kaldırmaz.
2. Kaynak hesap verisinin tek metinsel temsilde taşınmasını açıklar. Burada birleştirme ifadesi veya ayırıcı verilmez; ders, görünür alan sayısının bilgi akışını sınırlamadığıdır.
3. Yanıttaki değerlerin hesapla ilişkisi ve belirtilen yönetici oturumu ayrı sonuçlardır. Görünen metni ayrıştırabildiğini varsaymak gerçek girişin gerçekleştiğini kanıtlamaz.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Sentetik ad ve durum alanlarını tek metinde temsil eden örnekte ayırıcı belirsizliği ve null değerler ayrıca incelenebilir. Normal ürün yanıtı pozitif işlev kontrolü; hesap alanlarının ürün rolüne kapalı olması negatif gizlilik kontrolüdür.

## Yanlış pozitif ve alternatif açıklamalar

Yanlış satır eşleştirmesi, kesilmiş çıktı, ayırıcının veri içinde bulunması veya null davranışı görünen metnin yanlış yorumlanmasına yol açar. Bunlar yeni veriyle karıştırılmamalıdır.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Sorgu yapısını parametre bağlamayla koru, hesap tablolarını ürün rolünden ayır ve parola saklama tasarımını düzelt. Çıktıyı tek kolona daraltmak bir güvenlik bariyeri değildir.

## Yeniden test sınırı

Bu not canlı regresyon sonucu değildir. Sahte verili yerel bir test tasarımında normal işlevi, girdi/veri ayrımını ve ilgili gizlilik koşulunu ayrı doğrula; ayrıntılı hata veya zaman farkının kaybolması tek başına kök neden düzeltmesi sayılmaz.

## Alıştırmanın gerekçeli cevabı

Arayüzde yalnız bir metin alanı bırakmak neden veri ifşasını önlemez?

Tek metin alanı çok sayıda mantıksal bilgiyi temsil edebilir. Güvenlik sınırı çıktı kolon sayısı değil, sorgunun neye erişebildiği ve dış girdinin yapı oluşturamamasıdır.

## Tamamlanma ve araç koşulu

Kategori filtresi bağlamında kullanıcı adı ve parola verilerinin elde edilmesi, ardından belirtilen yönetici hesabıyla giriş yapılması istenir. Kaynak başlığı tek sonuç kolonundan çoklu değerin taşınmasına odaklanır.

Bu not yalnız kamu kaynağını yorumlar; Burp, lab oturumu, veri çıkarma veya giriş işlemi yürütülmedi. Çalıştırılabilir SQL, istek şablonu, parola ve otomasyon verilmez. 

İlgili dersler: [PF07 - SQL Veritabanında Yapı Değer ve Yetkiyi Ayırmak](../temeller/ps-pf07.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md) · [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md)

## Kaynak okuma sınırı

Kart, varsa Note/Hint ve yazılı Solution gövdesi okundu; kod ve gizli değer blokları redakte edildi. Kavramsal akış kaynak çözümünün gerekçesidir; kontrol, savunma ve alıştırma editoryal öğretim ekidir. Hint’in bağlı cheat sheet’i açılmadı; birleştirme sözdizimi veya veri çıkarma dizisi aktarılmadı. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (4) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-multiple-values-in-single-column)
