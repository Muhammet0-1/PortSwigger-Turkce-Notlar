---
id: ps-s3d6e88f58ac0
title: Ayrıntılı Hata Yanıtında Veri İfşası Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- PF07
- PF10
- PF03
kaynaklar:
- https://portswigger.net/web-security/sql-injection/blind/lab-sql-injection-visible-error-based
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

# Ayrıntılı Hata Yanıtında Veri İfşası Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/sql-injection/blind/lab-sql-injection-visible-error-based) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Ayrıntılı veritabanı hatası, bir sorun bildiriminden fazlasını taşıyabilir: sorgu bağlamı ve dönüşüm sırasında kullanılan veri hata metnine girebilir. Kaynakta normal sonuçların kapalı olması bu yan kanalı kapatmaz. Sözdizimi hatası, tür beklentisi ve veri ifşa eden çalışma hatası aynı kategoriye indirilmemelidir.

## Kamu çözümünün açıklamalı akışı

1. Kaynak ilk ayrıntılı hatada sorgu yapısının ve girdinin konumunun görünmesini açıklar. Bu, hassas kayıt ifşasından önce gelen farklı bir bilgi açığıdır.
2. Yazılı çözüm mantıksal ifade ve veri türü beklentilerinin farklı hata sınıfları oluşturduğunu gösterir. Bu not dönüştürme fonksiyonu veya sorgu ifadesi üretmez.
3. Kaynak uzunluk nedeniyle kesilme ve alt ifadenin birden çok satır üretmesi gibi ek nedenleri ayırır. Bu ayrımlar hata mesajının neden değiştiğini açıklamak içindir; operasyonel kısaltma veya satır seçme tarifi verilmez.
4. Son hata sınıfında hesap verisinin tanılama kanalına girmesi, ardından kartın yönetici oturumu hedefi anlatılır. Kaynaktaki ilk kayıt gözlemi genel bir veritabanı sıralama garantisi değildir.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Sahte veri kullanan hata modeli, istemciden gelen işaret ile sunucudaki sabit kaydı ayırmalıdır. Uzun ve kısa normal girdilerin farklı hata üretmesi, kesilme etkisini gösterir; kendiliğinden veri ifşası sayılmaz.

## Yanlış pozitif ve alternatif açıklamalar

İstek metninin hatada aynen görünmesi gerçek kayıt ifşası değildir. Kesilmiş ifade, birden fazla kayıt, tür uyumsuzluğu ve maskeleme farklı açıklamalardır. İlk satırın kimliği sıralama sözleşmesi olmadan genellenmez.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Bağlı değerlerle sorgu yapısını koru; genel hata yanıtı kullan ve tanılama loglarında sorgu/credential dökümünü engelle. Girdi uzunluk sınırı hata mesajındaki etkiyi değiştirebilir ama sorgu güvenliğinin yerine geçmez.

## Yeniden test sınırı

Bu not canlı regresyon sonucu değildir. Sahte verili yerel bir test tasarımında normal işlevi, girdi/veri ayrımını ve ilgili gizlilik koşulunu ayrı doğrula; ayrıntılı hata veya zaman farkının kaybolması tek başına kök neden düzeltmesi sayılmaz.

## Alıştırmanın gerekçeli cevabı

Ayrıntılı hata içinde bir değer görmek neden onun veritabanından geldiğini kanıtlamaz?

Değer yalnız istemci girdisinin yansıması olabilir. Veri kaynağı, hata sınıfı ve sunucunun eklediği içerik ayrılmadan kayıt ifşası veya hesap etkisi ileri sürülemez.

## Tamamlanma ve araç koşulu

Analitik izleme cookie’sinin kullanıldığı SQL sorgusundan belirtilen yönetici hesabının parolasının ifşa edilmesi ve ardından bu hesapla giriş yapılması istenir. Normal sorgu sonucu doğrudan gösterilmez.

Bu not yalnız kamu kaynağını yorumlar; Burp, lab oturumu, veri çıkarma veya giriş işlemi yürütülmedi. Çalıştırılabilir SQL, istek şablonu, parola ve otomasyon verilmez. 

İlgili dersler: [PF07 - SQL Veritabanında Yapı Değer ve Yetkiyi Ayırmak](../temeller/ps-pf07.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md) · [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md)

## Kaynak okuma sınırı

Kart, varsa Note/Hint ve yazılı Solution gövdesi okundu; kod ve gizli değer blokları redakte edildi. Kavramsal akış kaynak çözümünün gerekçesidir; kontrol, savunma ve alıştırma editoryal öğretim ekidir.  Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/sql-injection/blind/lab-sql-injection-visible-error-based)
