---
id: ps-sd655f5ef50f9
title: Giriş Hatasının Hesap Varlığını ve Kimlik Kanıtını Ayırmaması Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses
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

# Giriş Hatasının Hesap Varlığını ve Kimlik Kanıtını Ayırmaması Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Hipotez: uygulama kullanıcı kaydını bulma ve parolayı doğrulama aşamalarını farklı dış yanıtlarla ayırdığı için kimlik doğrulanmadan hesap varlığı anlaşılabilir. Bu bilgi sızıntısı, parola kabulü ve hesap oturumu üç ayrı iddiadır. Yanıt boyu yalnız ilk ipucudur; boy farkının nedenini hata içeriği açıklar.

## Kamu çözümünün açıklamalı akışı

1. Kaynak normal başarısız girişleri yanıt boyu ve metin anlamı açısından karşılaştırır. Öğretim açısından belirleyici olan, aynı başarısız sonuç içinde iki farklı kullanıcı-varlığı sınıfının açığa çıkmasıdır.
2. Farkın uygulamanın hesap bulma dalına bağlı olduğu açıklanır; rastgele bir uzun yanıtın tek başına geçerli kullanıcı kanıtı olmadığı korunur.
3. Kaynak sonraki aşamada parola doğrulamasının ayrı sonucunu ele alır. Kullanıcı varlığını öğrenmek parola bilindiği veya yetkili oturum oluştuğu anlamına gelmez; aday değerler ve deneme otomasyonu burada aktarılmaz.
4. Resmî son koşul hesap sayfasının doğru kullanıcı bağlamında açılmasıdır. Yönlendirme veya başarılı HTTP kodu, bu son principal ve erişim kontrolünün yerine geçmez.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

İstemci görünümü, sunucu kimliği ve son hesap işlemi ayrı değerlendirilir. Aynı başlangıç oturumu ve uygulama durumu altında yalnız ilgili koşulu değiştiren karşılaştırma tasarlanır. Aşağıdakiler kaynak temelli kontrol tasarımıdır, bu görevde yürütülmüş test değildir.

**Pozitif kontrol:** Kendi kontrollü hesabının normal ve geçerli kimlik kanıtıyla kendi hesap sayfasına ulaşması, işlevin çalıştığını gösteren baseline’dır.

**Negatif kontrol:** Sentetik mevcut ve mevcut olmayan kullanıcı için başarısız kimlik kanıtı, hesap varlığını ayırt ettirmeyen dış yanıt üretmelidir; ikisi de korunan hesap verisini açmamalıdır.

## Yanlış pozitif ve alternatif açıklamalar

CSRF yenilemesi, dinamik hata kimliği veya yerelleştirme yanıt boyunu değiştirebilir. Farklı hata sayfası, parola veya hesap yetkisi bulunduğu anlamına gelmez.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Başarısız girişlerin dış hata sözleşmesini birleştir; hesap-varlığı dallarını görünür kılma, sunucuda doğru kimlik doğrulamasını ve hesap/kaynak/risk tabanlı sınırlamayı birlikte uygula.

## Yeniden test sınırı

Normal izinli akış korunurken bu lab için tanımlanan negatif kontrolün güvenli biçimde reddedildiği değerlendirilmelidir. Son principal, doğrulama seviyesi ve hesap durumu ayrı kayıtlar olmalı; burada yeniden test yapılmadı.

## Alıştırmanın gerekçeli cevabı

Alıştırma: iki hata metni farklı, fakat her ikisinde hesap sayfası kapalı. Desteklenen iddia nedir; hangi iki sonuç henüz yoktur?

Hata farkı hesap varlığı sızıntısı hipotezini destekleyebilir. Parolanın doğrulandığı ve hedef hesap oturumunun oluştuğu henüz gösterilmemiştir.

## Tamamlanma ve araç koşulu

Resmî lab, geçerli kullanıcı adının belirlenmesi ve o kullanıcının parola kanıtı üzerinden giriş yapılarak hesap sayfasına erişilmesini ister. Bu not aday liste veya parola bulma işlemi içermez.

Kaynak Burp ve browser gözlemlerini kullanır. Burada araç çalıştırma, parola/OTP denemesi, makro, credential saldırı betiği, exploit teslimi veya hesap değişikliği yapılmadı. Aday listeler, parola/token/cookie değerleri, saldırı dizileri ve operasyonel otomasyon ayarları notta bulunmaz.

İlgili dersler: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu lab kartı, varsa Hint/Note ve Solution açıklamaları redakte edilmiş gösterim üzerinden okundu. Solution yanıt boyu, hata sınıfı, giriş sonucu ve hesap sayfasını ayrı aşamalarda ele alır; toplu deneme düzeni yeniden üretilmedi. Bağlı community videoları ve aday değer listeleri açılmadı. Kaynak prosedürünün gerekçesi kavramsal olarak sentezlendi; kullanıcı lab ilerlemesi bilinmiyor. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (0) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)
