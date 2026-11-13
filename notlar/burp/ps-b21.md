---
id: ps-b21
title: Session validity ve güvenilir oturum yenileme
tur: ders
seviye: orta
on_kosullar:
- B20
- PF03
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/session-management/maintaining-authenticated-session
- https://portswigger.net/burp/documentation/desktop/settings/sessions/session-handling-rules
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Community / Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B20](ps-b20.md), [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Community / Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Session validity ve güvenilir oturum yenileme

## Hedef ve ön koşul

[B20 - Macro bağımlılıkları CSRF ve yanıt çıkarımı](ps-b20.md) sonrasında “oturum geçerli” kararını ölçülebilir bir oracle'a bağla. Kuralın 200 kodu veya “Welcome” kelimesi görmesi doğru hesapla giriş yapıldığının kanıtı olmayabilir. Kaynak Community/Professional etiketli; login veya macro çalıştırılmadı.

## Önce geçerli ve geçersiz durumu öğren

Resmî [authenticated session iş akışı](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/session-management/maintaining-authenticated-session), önce geçersiz oturumun yanıtını tanımayı, sonra rule/macro kurmayı ve son olarak güncellenmiş oturumu kontrol etmeyi öğretir. Bu derste kaynak demodaki hesap/hostname yerine kendi sentetik senaryomuz kullanılıyor.

Yerel `/training/account` için geçerli A oturumu `{"user":"A"}`; geçersiz oturum 302 `Location: /training/login`; servis arızası ise 503 gövdesinde “login service unavailable” dönsün. “login” dizgesini bütün body'de aramak, arıza durumunu geçersiz oturumla karıştırabilir. Aranacak konum, literal/regex, büyük-küçük harf ve eşleşmenin valid/invalid anlamı açıkça seçilir.

## Hangi yanıt inceleniyor

Validity eylemi mevcut isteği veya macro'yu gönderebilir; macro kullanıldığında son yanıt incelenir. Mevcut istek gönderilip geçerli bulunursa o isteğe sonradan eylem uygulamak mümkün değildir. [Session validity ayrıntıları](https://portswigger.net/burp/documentation/desktop/settings/sessions/session-handling-rules#check-session-is-valid). Bu yüzden kontrol için state değiştiren asıl POST'u kullanmak, “yalnız oturum kontrol ettim” beklentisini bozabilir.

Özgün tasarımda zararsız, dar bir account kontrol isteği seçilir. Uygulama bu istekte bile state değiştiriyorsa alternatif oracle gerekir; GET metodu tek başına zararsızlık kanıtı değildir. Geçerliliği her N istekte kontrol etme maliyeti azaltabilir, fakat aradaki expiry boşluğunu kabul etmiş olursun. Bu tercih çalışma amacına göre kaydedilir.

## Yenileme ile gerçek başarıyı ayır

Invalid durumda macro veya browser ile session recovery yapılabilir. Yeni cookie almak, doğru kullanıcıyla doğru adımın tamamlandığını garanti etmez. Login redirect zinciri, MFA veya anti-CSRF bağımlılığı tamamlanmamış olabilir. Son kontrol yeni oturumla beklenen account/rol verisidir.

Örnek olumsuz durum: recovery B hesabını açtı; A adına devam edildi sanılıyor. Teknik olarak geçerli session vardır ama test bağlamı yanlıştır. Bu yüzden oracle “oturum var mı?” ve “beklenen kullanıcı mı?” sorularını ayrı içerir. Uygulamanın durumuna göre timeout/503 gibi belirsiz yanıtlar login döngüsünü tetiklemek yerine durup incelenmelidir; bu dersin önerdiği kontrollü tasarım budur.

## Kontrol kümesi

Pozitif: geçerli A doğru algılanır, gereksiz login yapılmaz. Negatif: süresi dolmuş A recovery tetikler. Karşıörnek: geçerli B, A yerine kabul edilmez. Arıza kontrolü: 503, session expiry kanıtı sayılmaz. Bu dört durum olmadan “otomatik login çalıştı” sonucu eksiktir. Başarısızlıkta daha fazla deneme yapmak yerine kaynak yanıtı, redirect ve token bağımlılığını incele.

<details><summary>Alıştırmalar ve çözümler</summary>

1. 503 body'de login kelimesi var. Oturum kesin geçersiz mi? Hayır, yanlış oracle servis arızasını sınıflandırıyor olabilir.
2. Validity mevcut satın alma POST'unu gönderdi. Sonra csrf eklemek mümkün mü? Gönderim gerçekleşmiş olabilir; eylem sırası ve işlem etkisi nedeniyle kontrol isteği ayrı tasarlanmalıdır.
3. Dört durumlu tabloyu doldur: valid A=devam; expired A=yenile ve doğrula; valid B=kimlik uyuşmazlığı; 503=belirsiz/teşhis. Bu durum ayrımı kör login tekrarını önler.

</details>


## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Maintaining an authenticated session](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/session-management/maintaining-authenticated-session)
- [Session handling rule editor](https://portswigger.net/burp/documentation/desktop/settings/sessions/session-handling-rules)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/testing-workflow/vulnerabilities/session-management/maintaining-authenticated-session)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/sessions/session-handling-rules)
