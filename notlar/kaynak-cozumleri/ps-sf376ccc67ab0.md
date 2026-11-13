---
id: ps-sf376ccc67ab0
title: İkinci Faktörün İlk Faktördeki Hesapla Bağlanmaması Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-broken-logic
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

# İkinci Faktörün İlk Faktördeki Hesapla Bağlanmaması Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-broken-logic) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Hipotez: ikinci faktör aşamasının hangi hesabı doğruladığı, birinci faktörde sunucunun belirlediği principal yerine istemcinin taşıdığı kimlik bilgisinden seçiliyorsa iki kanıt farklı hesaplara uygulanabilir. Challenge üretimi, challenge doğrulaması ve tam oturumun sahibi aynı sunucu işlemine bağlanmalıdır.

## Kamu çözümünün açıklamalı akışı

1. Kaynak öğrenenin normal MFA akışını, kendi e-posta kanalı ve ara oturumuyla ilişkilendirir. İlk faktörün sahibi ile ikinci faktörün hedef hesabı ayrı kayıt alanları olarak düşünülebilir.
2. İkinci aşamadaki hesap seçiminin ilk kanıta güvenli biçimde bağlı olmadığı açıklanır. Kök kusur, işlem kimliğinin istemciden yeniden seçilebilmesidir; alan adı ve hesap değiştirme dizisi burada verilmez.
3. Kaynak challenge’ın varlığı ve doğrulama sonucu için ayrı koşullar gerektiğini gösterir. Hedef kullanıcının kendiliğinden giriş yapmayacağı bilgisi, challenge yaşam döngüsünü varsaymak yerine açıklamayı gerektirir.
4. Son sonuç hedef hesabın hesap sayfasıdır. Başka kullanıcının challenge’ının üretilmesi, ikinci faktörün kabulü ve tam oturumun doğru principalı aynı kanıt sayılmaz; OTP araması yapılmadı.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

İstemci görünümü, sunucu kimliği ve son hesap işlemi ayrı değerlendirilir. Aynı başlangıç oturumu ve uygulama durumu altında yalnız ilgili koşulu değiştiren karşılaştırma tasarlanır. Aşağıdakiler kaynak temelli kontrol tasarımıdır, bu görevde yürütülmüş test değildir.

**Pozitif kontrol:** Kendi kontrollü kullanıcının iki faktörü aynı işlemde tamamlandığında tam oturum yine aynı kullanıcıya ait olmalıdır.

**Negatif kontrol:** Başka kullanıcıya veya başka giriş işlemine ait ikinci faktör kanıtı, mevcut kısmi oturumu tam doğrulanmış yapmamalıdır; başarısız çapraz bağ hiçbir yeni hesap oturumu oluşturmamalıdır.

## Yanlış pozitif ve alternatif açıklamalar

Kendi ikinci faktör kodunun kabul edilmesi hedef hesabın doğrulandığını göstermez. Önceden açık hedef oturumu veya yanlış aktöre ait yönlendirme, kimlik karışmasını gizleyebilir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Challenge’ı sunucu tarafında ilk principal, işlem, süre ve tek kullanım koşuluna bağla. Hesap kimliğini doğrulama isteğinden yeniden seçme; deneme bütçesini işlem yenilenmesiyle kaybolmayacak biçimde uygula.

## Yeniden test sınırı

Normal izinli akış korunurken bu lab için tanımlanan negatif kontrolün güvenli biçimde reddedildiği değerlendirilmelidir. Son principal, doğrulama seviyesi ve hesap durumu ayrı kayıtlar olmalı; burada yeniden test yapılmadı.

## Alıştırmanın gerekçeli cevabı

Alıştırma: ikinci faktör geçerli ama ilk faktör başka kullanıcıya ait. İki geçerli kanıt neden yine de geçerli MFA değildir?

MFA iki bağımsız doğru cevabın rastgele birleşimi değildir; aynı principal ve aynı giriş işlemi için bütünleşmiş kanıt gerekir. Hesap bağı yoksa güven seviyesi yanlış kullanıcıya taşınabilir.

## Tamamlanma ve araç koşulu

Kartta öğrenenin kendi hesabı ve kendi ikinci faktör kanalı verilir; hedef lab kullanıcısının hesap sayfasına erişim istenir. Hedef kullanıcının kendisinin giriş başlatmayacağı açık Hint olarak belirtilir. Canlı giriş yapılmadı.

Kaynak Burp ve browser gözlemlerini kullanır. Burada araç çalıştırma, parola/OTP denemesi, makro, credential saldırı betiği, exploit teslimi veya hesap değişikliği yapılmadı. Aday listeler, parola/token/cookie değerleri, saldırı dizileri ve operasyonel otomasyon ayarları notta bulunmaz.

İlgili dersler: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu lab kartı, varsa Hint/Note ve Solution açıklamaları redakte edilmiş gösterim üzerinden okundu. Kart Hint, challenge oluşturma koşulu ve ikinci aşamadaki kimlik bağı kaynakta okundu; kod deneme düzeni, cookie/parametre değeri ve araç ayarı aktarılmadı. Bağlı community videoları ve aday değer listeleri açılmadı. Kaynak prosedürünün gerekçesi kavramsal olarak sentezlendi; kullanıcı lab ilerlemesi bilinmiyor. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (0) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-broken-logic)
