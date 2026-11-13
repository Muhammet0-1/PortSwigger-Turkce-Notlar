---
id: ps-s009e3a07c8cd
title: Giriş Sorgusunda Kimlik Kararının Güven Sınırı Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- PF07
- PF10
- PF03
kaynaklar:
- https://portswigger.net/web-security/sql-injection/lab-login-bypass
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF07](../temeller/ps-pf07.md), [PF10](../temeller/ps-pf10.md), [PF03](../temeller/ps-pf03.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Giriş Sorgusunda Kimlik Kararının Güven Sınırı Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/sql-injection/lab-login-bypass) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Kimlik doğrulama sorgusu, güvenilmeyen bir form alanını sorgu yapısı olarak yorumladığında hesap seçimi ile credential kontrolünün ilişkisi bozulabilir. Kaynak örneği, kullanıcının bildiği parolayı normal biçimde doğrulamasından farklı bir kimlik kararı üretir. Oturumun oluşturulması ile bu oturumun yetkileri ayrıca değerlendirilir.

## Kamu çözümünün açıklamalı akışı

1. Kaynak giriş isteğini inceler; buradaki hassas karar herhangi bir satırın bulunması değil hangi hesabın doğrulandığıdır.
2. Kamu çözümündeki değişiklik kullanıcı alanının sorgu mantığına karışmasına dayanır. Operatör, yorum işareti veya form değeri verilmez; açıklanan kırılma veri ile kimlik kararının ayrılmamasıdır.
3. Kartın son koşulu yönetici hesabıyla oturumdur. Bir başarılı HTTP yanıtı ya da giriş sayfasından ayrılma bu hesabın doğrulandığını tek başına göstermez.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal doğru credential sentetik hesabı açmalı; yanlış credential aynı hesap için reddedilmelidir. Önceden açık oturumun olmadığı başlangıç ile mevcut oturumun sürdüğü durum ayrı kaydedilir.

## Yanlış pozitif ve alternatif açıklamalar

Oturumun eskiden açık olması, otomatik giriş, yalnız görsel başarı mesajı veya anonim sayfaya yönlendirme bypass kanıtı değildir. Yetki sayfasının adı da gerçek aktörün kimliğinin yerine geçmez.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Hesap aramasında parametre bağlama kullan; parola doğrulamasını uygun hash doğrulayıcısıyla ayrı yap ve yalnız başarı sonrası oturum üret. Hata mesajını genel tutmak tek başına sorgu yapısını güvenli kılmaz.

## Yeniden test sınırı

Bu not canlı regresyon sonucu değildir. Sahte verili yerel bir test tasarımında normal işlevi, girdi/veri ayrımını ve ilgili gizlilik koşulunu ayrı doğrula; ayrıntılı hata veya zaman farkının kaybolması tek başına kök neden düzeltmesi sayılmaz.

## Alıştırmanın gerekçeli cevabı

Giriş yanıtı yönlendirme içerdiğinde yönetici oturumunu neden varsayamazsın?

Yönlendirme anonim akışın veya eski oturumun sonucu olabilir. Son koşul, yeni doğrulama kararı ve oturumun belirtilen yönetici kimliğine bağlanmasıdır.

## Tamamlanma ve araç koşulu

Giriş işlevindeki SQL enjeksiyonunun ardından kaynakta belirtilen yönetici hesabı olarak oturum açılması istenir. Hesap adı ve credential değerleri bu nota alınmaz.

Bu not yalnız kamu kaynağını yorumlar; Burp, lab oturumu, veri çıkarma veya giriş işlemi yürütülmedi. Çalıştırılabilir SQL, istek şablonu, parola ve otomasyon verilmez. 

İlgili dersler: [PF07 - SQL Veritabanında Yapı Değer ve Yetkiyi Ayırmak](../temeller/ps-pf07.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md) · [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md)

## Kaynak okuma sınırı

Kart, varsa Note/Hint ve yazılı Solution gövdesi okundu; kod ve gizli değer blokları redakte edildi. Kavramsal akış kaynak çözümünün gerekçesidir; kontrol, savunma ve alıştırma editoryal öğretim ekidir.  Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (4) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/sql-injection/lab-login-bypass)
