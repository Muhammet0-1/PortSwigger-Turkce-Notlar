---
id: ps-s416bae99bd8e
title: Birinci Faktör Sonrası Oturumun Tam Doğrulanmış Sayılması Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass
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

# Birinci Faktör Sonrası Oturumun Tam Doğrulanmış Sayılması Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Hipotez: ikinci faktör ekranının gösterilmesi ile korunan endpointin ikinci faktörü zorunlu tutması farklı kontrollerdir. Kaynakta parola aşaması sonrası oluşan oturum, sunucuda gerekli assurance durumu denetlenmeden hesap verisine erişebilir. İkinci faktörün ekranda bulunması güvenlik durum makinesi oluşturmaz.

## Kamu çözümünün açıklamalı akışı

1. Kaynak önce izinli kendi hesap akışında parola, e-postayla gelen ikinci faktör ve hesap sayfası durumlarını ayırır. Bu, tam girişin hangi aşamalarla tanımlandığını gösterir.
2. Hedef hesap için birinci faktör kanıtı kartın başlangıç koşuludur; bu aşamada elde edilmiş yeni bir parola etkisi iddia edilmez.
3. Kaynak korunan sayfanın yarım doğrulanmış oturumu kabul ettiğini gösterir. Kök neden bir arayüz geçişi değil, erişim noktasında eksik ikinci-faktör state denetimidir.
4. Sonuç hedef hesabın sayfasındaki sunucu verisiyle tanımlanır. İkinci faktör ekranının kaybolması veya bir yönlendirmenin izlenmesi kendi başına hesap erişimi kanıtı değildir.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

İstemci görünümü, sunucu kimliği ve son hesap işlemi ayrı değerlendirilir. Aynı başlangıç oturumu ve uygulama durumu altında yalnız ilgili koşulu değiştiren karşılaştırma tasarlanır. Aşağıdakiler kaynak temelli kontrol tasarımıdır, bu görevde yürütülmüş test değildir.

**Pozitif kontrol:** İki faktörü de tamamlayan kendi kontrollü oturumunun hesap sayfasını açması normal olumlu kontroldür.

**Negatif kontrol:** Yalnız ilk faktörü tamamlamış oturum korunan hesap verisine erişememeli; sunucu MFA tamamlanmasını beklemeli veya erişimi reddetmelidir.

## Yanlış pozitif ve alternatif açıklamalar

Eski tam doğrulanmış cookie, başka sekmeden kalan oturum veya herkese açık sayfa içeriği, MFA tamamlanmadan erişim varmış gibi görünebilir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

MFA durumunu sunucuda tut; her korunan işlemde gereken assurance seviyesini kontrol et. Kısmi oturuma tam hesap yetkisi verme, tamamlanınca session geçişini güvenli yap.

## Yeniden test sınırı

Normal izinli akış korunurken bu lab için tanımlanan negatif kontrolün güvenli biçimde reddedildiği değerlendirilmelidir. Son principal, doğrulama seviyesi ve hesap durumu ayrı kayıtlar olmalı; burada yeniden test yapılmadı.

## Alıştırmanın gerekçeli cevabı

Alıştırma: MFA ekranı görünmüyor fakat hesap API’si erişimi reddediyor. Hangi sonuç çıkarılamaz?

MFA bypass ile hesap erişimi gösterilmiş sayılmaz. Hesap API’sinin reddetmesi tek başına ret nedenini açıklamaz; ikinci faktörün doğru zorunlu tutulduğu veya bütün hesap uçlarının güvende olduğu sonucu da çıkarılamaz.

## Tamamlanma ve araç koşulu

Kartta hedef lab hesabının birinci faktör bilgisi verilir, ikinci faktör kodu verilmez. Resmî hedef ikinci faktör tamamlanmadan bu hesabın hesap sayfasına erişimdir; burada giriş yapılmadı.

Kaynak Burp ve browser gözlemlerini kullanır. Burada araç çalıştırma, parola/OTP denemesi, makro, credential saldırı betiği, exploit teslimi veya hesap değişikliği yapılmadı. Aday listeler, parola/token/cookie değerleri, saldırı dizileri ve operasyonel otomasyon ayarları notta bulunmaz.

İlgili dersler: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu lab kartı, varsa Hint/Note ve Solution açıklamaları redakte edilmiş gösterim üzerinden okundu. Kaynak normal tam giriş ile eksik ikinci faktörlü hesap erişimini karşılaştırır; rota ve oturum değerleri aktarılmadı. Bağlı community videoları ve aday değer listeleri açılmadı. Kaynak prosedürünün gerekçesi kavramsal olarak sentezlendi; kullanıcı lab ilerlemesi bilinmiyor. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (0) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass)
