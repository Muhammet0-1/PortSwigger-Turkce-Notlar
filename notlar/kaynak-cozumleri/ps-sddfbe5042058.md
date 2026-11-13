---
id: ps-sddfbe5042058
title: Giriş Başarısının Başka Hesabın Risk Sayacını Sıfırlaması Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/authentication/password-based/lab-broken-bruteforce-protection-ip-block
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Giriş Başarısının Başka Hesabın Risk Sayacını Sıfırlaması Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/authentication/password-based/lab-broken-bruteforce-protection-ip-block) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Hipotez: IP’ye bağlı başarısızlık sayacı, başka bir hesaba ait meşru giriş nedeniyle temizleniyorsa korunan hesabın birikmiş riski kaybolur. Sorun yalnız eşik miktarı değil, state’in hangi aktöre ve olay türüne bağlı olduğudur. Bir hesapta başarı başka bir hesabın başarısızlık geçmişini güvenilir biçimde silemez.

## Kamu çözümünün açıklamalı akışı

1. Kaynak başarısız girişlerin geçici kısıtlamaya yol açtığını gözler; bu, korumanın varlığını gösterir fakat bütün state geçişlerinin doğru olduğunu kanıtlamaz.
2. Meşru bir girişin aynı kaynak için tutulan başarısızlık geçmişini etkilediği açıklanır. Kavramsal sorun hesaplar arası state karışmasıdır; işlem sırası, deneme sayısı veya otomasyon reçetesi verilmez.
3. Kaynak son kullanıcı için parola kabulü ve oturum sonucu ayrımını korur. Sayaç davranışı tek başına parola elde edildiğini veya başka hesaba erişildiğini göstermez.
4. Tamamlanma hedef hesabın hesap sayfasıdır. Normal hesaba ait başarı response’unu hedef kullanıcının başarısı sanmamak için aktör kimliği her sonuçla ilişkilendirilir.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

İstemci görünümü, sunucu kimliği ve son hesap işlemi ayrı değerlendirilir. Aynı başlangıç oturumu ve uygulama durumu altında yalnız ilgili koşulu değiştiren karşılaştırma tasarlanır. Aşağıdakiler kaynak temelli kontrol tasarımıdır, bu görevde yürütülmüş test değildir.

**Pozitif kontrol:** Kontrollü normal kullanıcı geçerli girişle kendi hesabını açabilmeli; meşru kullanımın çalışması risk kayıtlarının sınırsız silinmesini gerektirmez.

**Negatif kontrol:** Bir kontrollü hesabın başarılı girişi, başka hesap için biriken başarısızlık/risk bütçesini silmemelidir. Risk state’i güvenlik politikasının tanımladığı kapsamda korunmalıdır.

## Yanlış pozitif ve alternatif açıklamalar

Engelin zamanla sona ermesi, worker değişimi veya farklı kısıtlama anahtarı, başarılı girişin sayacı temizlediği sanısını yaratabilir. Kendi hesabının başarısı hedef hesap erişimi değildir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Deneme bütçesini hedef hesap ve güvenilir kaynak/risk bağlarıyla kur; başarılı olay yalnız ilişkili state’i güncellesin. Kısıtlama, kullanıcıları dışarıdan kalıcı kilitlemeye dönüşmeyecek biçimde tasarlansın.

## Yeniden test sınırı

Normal izinli akış korunurken bu lab için tanımlanan negatif kontrolün güvenli biçimde reddedildiği değerlendirilmelidir. Son principal, doğrulama seviyesi ve hesap durumu ayrı kayıtlar olmalı; burada yeniden test yapılmadı.

## Alıştırmanın gerekçeli cevabı

Alıştırma: bir koruma yanlış girişleri sayıyor, fakat sayaç her hesapta ortak. Eşik değerini küçültmek temel sorunu neden çözmez?

State sahipliği hâlâ yanlıştır; başka hesabın olayı aynı ortak bütçeyi değiştirebilir. Hesap ve kaynak bağını düzeltmeden yalnız eşiği değiştirmek mantık kusurunu gidermez.

## Tamamlanma ve araç koşulu

Resmî hedef kartta belirtilen lab kullanıcısının parola kanıtı üzerinden giriş yapıp onun hesap sayfasına erişmektir. Parola adayı üretimi veya giriş denemesi yapılmadı.

Kaynak Burp ve browser gözlemlerini kullanır. Burada araç çalıştırma, parola/OTP denemesi, makro, credential saldırı betiği, exploit teslimi veya hesap değişikliği yapılmadı. Aday listeler, parola/token/cookie değerleri, saldırı dizileri ve operasyonel otomasyon ayarları notta bulunmaz.

İlgili dersler: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu lab kartı, varsa Hint/Note ve Solution açıklamaları redakte edilmiş gösterim üzerinden okundu. Kamu Hint alternatif araçlardan söz eder; kaynakta verilen sıralı credential otomasyonu, makro ve eklenti düzeni bu kavramsal nota taşınmadı. Bağlı community videoları ve aday değer listeleri açılmadı. Kaynak prosedürünün gerekçesi kavramsal olarak sentezlendi; kullanıcı lab ilerlemesi bilinmiyor. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (0) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/authentication/password-based/lab-broken-bruteforce-protection-ip-block)
