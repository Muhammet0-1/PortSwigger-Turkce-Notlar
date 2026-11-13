---
id: ps-s895f4fb6b4a5
title: Maskelenmiş Form Alanı ve Yetkisiz Hesap Verisinin Birleşmesi Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Maskelenmiş Form Alanı ve Yetkisiz Hesap Verisinin Birleşmesi Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Parola inputunun ekranda maskelenmesi, değer server yanıtında gönderiliyorsa onu clienttan saklamaz. Bu labda başka hesabın sayfasına erişim kusuru ile mevcut parolanın forma geri konması birleşir. İlk hata nesne düzeyi authorization, ikinci hata sırların gereksiz biçimde yanıt modeline alınmasıdır. Yönetici parolasına erişim daha sonra authentication üzerinden dikey yetki etkisine dönüşebilir; bu aşamalar aynı iddia değildir.

## Kamu çözümünün açıklamalı akışı

1. Kamu kartı hesap sayfasında mevcut parolanın maskeli inputa önceden yerleştirildiğini söyler. Normal kullanıcı görünümünde bile görsel maske ile sunucudan gelen veri arasında ayrım yapılmalıdır.
2. Kaynak çözümü hesap seçicisinin başka kullanıcıya ait sayfayı getirebildiğini ve bu yanıtın yönetici parolasını içerdiğini açıklar. Bir formun parolayı nokta karakterleriyle göstermesi, ham yanıtın güvenli olduğunu kanıtlamaz.
3. Resmî tamamlanma yönetici hesabıyla giriş ve belirtilen kullanıcıyı silme olarak iki ek koşul içerir. Bu not zinciri kavramsal olarak ayırır; parola, hesap adı veya giriş isteği içermez.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Aktörün oturumu, hedef nesnenin sahibi, istenen işlem ve işleme ait yetki kararı ayrı kaydedilir. Aşağıdaki kontroller açıklama amaçlı test tasarımıdır; bu görevde uygulanmadı.

**Pozitif kontrol:** Normal kullanıcı kendi hesap ayarlarını görebilir; parola değiştirme görünümü mevcut parolayı geri göndermeden çalışmalıdır. İzinli yönetici işlemi ayrı rol kontrolüdür.

**Negatif kontrol:** Normal kullanıcı başka hesabın ayar verisini alamamalı; kendi hesabında dahi mevcut parola yanıt metninde bulunmamalıdır. Maskenin görünmesi bu iki negatif koşuldan hiçbirini tek başına doğrulamaz.

## Yanlış pozitif ve alternatif açıklamalar

Inputta sabit placeholder bulunması gerçek parola ifşası değildir. Tarayıcı parola yöneticisinin yerel doldurduğu değer server yanıtına atfedilmemeli; son giriş hesabı da karıştırılmamalıdır.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Nesne sahipliği kontrolünü uygula; mevcut parolayı responsea veya forma geri koyma. Parolaları geri döndürülebilir biçimde saklama ve güvenli değiştirme akışını kullan. İfşa doğrulanmışsa ilgili sırları ve sessionları yaşam döngüsü politikasına göre geçersizleştir.

## Yeniden test sınırı

Normal izinli kullanım korunurken bu labın negatif kontrolündeki aktör/nesne/işlem birleşimi reddedilmelidir. Hem yanıt verisi hem kalıcı iş sonucu kontrol edilir; burada yeniden test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

Bir password inputta değer görünmesi her zaman serverın parolayı açığa çıkardığını kanıtlar mı?

Hayır; tarayıcının yerel doldurması veya sabit gösterim alternatiflerdir. Server yanıtındaki gerçek alan ile ilgili hesabın kimliği ilişkilendirilmelidir. Bu labın kaynağı serverın mevcut parolayı geri verdiğini açıklar; notta gerçek çıktı gözlenmiş değildir.

## Tamamlanma ve araç koşulu

Resmî kartın hedefi yönetici hesabının parolasını elde etmek, bu hesapla giriş yapmak ve belirtilen eğitim kullanıcısını silmektir. Parola okunmadı, giriş veya kullanıcı silme yapılmadı.

Kamu çözümünde tarayıcı ve bazı lablarda Burp ile gözlem anlatılır. Bu not araç komutu veya gönderilecek istek üretmez; canlı lab, login, launch, interception, hesap veya veri işlemi yapılmadı.

İlgili dersler: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu lab kartı ve Solution gövdesi değerler redakte edilerek sonuna kadar okundu. Akış özgün Türkçe mekanizma açıklamasıdır; endpoint, payload, kullanıcı, parola, token veya oturum değeri aktarılmaz. Bağlı community medya yalnız listelendi, açılmadı. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure)
