---
id: ps-c01
title: BSCP hazırlığı bağımsız çözüm ve mystery çalışma döngüsü
tur: ders
seviye: başlangıç-ileri
on_kosullar:
- PF01
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/certification/how-to-prepare
- https://portswigger.net/web-security/certification/practice-exam
- https://portswigger.net/web-security/certification/exam-hints-and-guidance/retaking-your-exam
- https://portswigger.net/web-security/certification/how-to-prepare/practitioner-labs-prep-step-one
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: BSCP ve practice için Professional; konu çalışmasında özellik bazında kontrol
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](../temeller/ps-pf01.md), [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** başlangıç-ileri  
**Edition:** BSCP ve practice için Professional; konu çalışmasında özellik bazında kontrol  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# BSCP hazırlığı bağımsız çözüm ve mystery çalışma döngüsü

## Amaç ve durum

Bu rotanın amacı bir cevabı hatırlamaktan, açık türü söylenmeyen bir uygulamada kanıt üretebilmeye geçmektir. Önce HTTP mesajı, oturum, yetkilendirme ve baseline/negatif kontrol kavramlarını öğren. BSCP isteğe bağlıdır; bu not sertifika satın alma veya sınav başlatma işlemi değildir. **Kullanıcının öğrenme ve Academy hesap durumu bilinmiyor.** Aşağıdaki tablo bir başarı dökümü değildir.

## Resmî rota ve hazır oluş

PortSwigger başlangıç rotasında Apprentice ve Practitioner konularının çalışılmasını, ardından konu içi ve karışık mystery alıştırmalarını önerir. Deneyimli aday rotası seçili Practitioner labları, ek çekirdek beceri labları, beş mystery denemesi ve practice aşamasından oluşur. Kaynağın “bağımsız” ölçütü, resmî çözüme bakmadan ilerleyebilmektir; hazırlık listesi sınav sorularının listesi değildir. [Hazırlık rehberi](https://portswigger.net/web-security/certification/how-to-prepare)

Kendini “XSS biliyorum” diye değerlendirmek yerine üç gözlenebilir beceri seç: veri akışını çizmek; aynı iddiayı bozan negatif kontrol kurmak; düzeltmenin neden işe yaradığını açıklamak. Bir labı çözümle bitirmek değerlidir ama bunun kaydı `çözümle çalışıldı` olmalıdır. Ertesi gün farklı parametre veya akışla yeniden çözmek, ezber ile aktarımı ayırır. Bu değerlendirme yöntemi burada tasarlanmış öğretim önerisidir; PortSwigger puanlama sistemi değildir.

## Konu bilinmeden çalışma

Mystery alıştırmasında başlıktan açık türü çıkarmaya çalışma. Önce uygulamanın normal işini, kullanıcı rollerini, nesnelerini, durum değiştiren uçlarını ve güven sınırlarını yaz. “Arama kutusu var, SQLi vardır” yerine “Bu alan sunucuda hangi işleme gidiyor, tür ve hata davranışı değişiyor mu?” sorusunu kur.

Bir deneme kartı şu alanları taşısın:

| Alan | Sentetik örnek |
|---|---|
| Gözlem | Kendi profil güncellemem ikinci istekte token yeniliyor |
| Hipotez | Eski token oturuma bağlanmıyor olabilir |
| Kontrol | Aynı oturumdaki geçerli token ile baseline |
| Tek değişken | Yalnız tokenın hangi oturuma ait olduğu |
| Beklenen ayrım | İzinli işlem kabul, diğer oturumun tokenı ret |
| Alternatif açıklama | Oturum zaman aşımı, farklı cookie veya tekrar koruması |
| Sonuç | Gözlenen veri ve hipotezin kalan belirsizliği |

Bu kart CSRF bulgusu ilan etmez; önce normal akışı sabitler. Bilinmeyen bir parametreye rastlamak da saldırı yetkisi üretmez. Kartın hedefi yalnız kullanıcının tahsisli labı veya yerel model olmalıdır.

İpuçlarını sırayla kullan: önce güven sınırını sor; sonra yanlış varsayımı düşün; en son ilgili mekanizmanın notuna dön. Çözüm okunduğunda bu olayı kaydet, aynı denemeyi sonradan “bağımsız çözüldü”ye çevirmeden ayrı bir tekrar aç.

## Practice ile çalışma

Kamu practice rehberindeki karşılaştırmaya göre practice iki saat ve bir uygulama; gerçek sınav dört saat ve iki uygulamadır. Practice yeniden başlatılabilir; gerçek sınavda başlayan süre geri alınmaz. İkisinin ortak hazırlık amacı, ipucu verilmeden keşif ve etkiyi birleştirmektir. [Practice rehberi](https://portswigger.net/web-security/certification/practice-exam)

Süreyi ölçmeden önce yöntemi düzgün kur. Sonraki tekrarında haritalama, hipotez sınama ve kanıt açıklama sürelerini ayrı kaydet. Bir başarısız testten sonra aynı girdiyi değişmeden tekrar etmek yeni bilgi sağlamıyorsa dur; hangi varsayımın sınanmadığını yaz. Süre bütçesi tek bir payload'a bağlanmayı engeller, aceleyle sonuç uydurmayı haklı çıkarmaz.

## Başarısız denemeyi teşhis etme

PortSwigger tekrar rehberi üç farklı sorunu ayırır: açık bulunup etkisi gösterilememesi, sürenin yetmemesi ve açık bulunamaması. Birincisinde mekanizma/etki bağını; ikincisinde hedefli araç kullanımı ve keşif akışını; üçüncüsünde uygulama haritası ve zayıf konuları tekrar çalışmayı önerir. [Tekrar rehberi](https://portswigger.net/web-security/certification/exam-hints-and-guidance/retaking-your-exam)

Kendi teşhisinde **bilgi eksiği**, **araç durumu** ve **kanıt eksiğini** ayır. Oturum geçersizken aynı isteği yeniden göndermek payload sorunu değildir. Başka kullanıcının nesnesini göstermeyen iki 200 yanıtı yetki ihlalini kanıtlamaz. Sadece hata metni değişen bir girdi de veri sızıntısı göstermez. İleriye taşınacak kayıt, “çalışmadı” yerine değişen alanı, kontrolü ve reddedilen açıklamayı içermelidir.

## Kaynakta gözlenen 23 hazırlık labı

Bu liste, hazırlık sayfasının 23 `widget-lab-id` değerinin güncel Academy kataloğuyla çevrimdışı eşlenmesidir. 23/23 kimlik çözüldü; lablar başlatılmadı. Özgün ad ve seviye korunur. Bu seçki tüm müfredatın veya sınav kapsamının sayısı değildir. [Resmî hazırlık listesi](https://portswigger.net/web-security/certification/how-to-prepare/practitioner-labs-prep-step-one)

| Konu | Resmî hazırlık labı | Seviye |
|---|---|---|
| File upload vulnerabilities | [Web shell upload via extension blacklist bypass](https://portswigger.net/web-security/file-upload/lab-file-upload-web-shell-upload-via-extension-blacklist-bypass) | PRACTITIONER |
| OAuth authentication | [OAuth account hijacking via redirect_uri](https://portswigger.net/web-security/oauth/lab-oauth-account-hijacking-via-redirect-uri) | PRACTITIONER |
| HTTP Host header attacks | [SSRF via flawed request parsing](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-ssrf-via-flawed-request-parsing) | PRACTITIONER |
| SQL injection | [SQL injection attack, querying the database type and version on MySQL and Microsoft](https://portswigger.net/web-security/sql-injection/examining-the-database/lab-querying-database-version-mysql-microsoft) | PRACTITIONER |
| Cross-site scripting | [Exploiting cross-site scripting to capture passwords](https://portswigger.net/web-security/cross-site-scripting/exploiting/lab-capturing-passwords) | PRACTITIONER |
| Cross-site request forgery (CSRF) | [CSRF where token validation depends on request method](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-validation-depends-on-request-method) | PRACTITIONER |
| XML external entity (XXE) injection | [Blind XXE with out-of-band interaction via XML parameter entities](https://portswigger.net/web-security/xxe/blind/lab-xxe-with-out-of-band-interaction-using-parameter-entities) | PRACTITIONER |
| Clickjacking | [Multistep clickjacking](https://portswigger.net/web-security/clickjacking/lab-multistep) | PRACTITIONER |
| Server-side request forgery (SSRF) | [SSRF with filter bypass via open redirection vulnerability](https://portswigger.net/web-security/ssrf/lab-ssrf-filter-bypass-via-open-redirection) | PRACTITIONER |
| Cross-origin resource sharing (CORS) | [CORS vulnerability with trusted insecure protocols](https://portswigger.net/web-security/cors/lab-breaking-https-attack) | PRACTITIONER |
| HTTP request smuggling | [Exploiting HTTP request smuggling to deliver reflected XSS](https://portswigger.net/web-security/request-smuggling/exploiting/lab-deliver-reflected-xss) | PRACTITIONER |
| Server-side template injection | [Server-side template injection in an unknown language with a documented exploit](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-in-an-unknown-language-with-a-documented-exploit) | PRACTITIONER |
| Insecure deserialization | [Using application functionality to exploit insecure deserialization](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-using-application-functionality-to-exploit-insecure-deserialization) | PRACTITIONER |
| Path traversal | [File path traversal, traversal sequences stripped non-recursively](https://portswigger.net/web-security/file-path-traversal/lab-sequences-stripped-non-recursively) | PRACTITIONER |
| Access control vulnerabilities | [Multi-step process with no access control on one step](https://portswigger.net/web-security/access-control/lab-multi-step-process-with-no-access-control-on-one-step) | PRACTITIONER |
| Authentication | [Broken brute-force protection, IP block](https://portswigger.net/web-security/authentication/password-based/lab-broken-bruteforce-protection-ip-block) | PRACTITIONER |
| Business logic vulnerabilities | [Insufficient workflow validation](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-insufficient-workflow-validation) | PRACTITIONER |
| WebSockets | [Manipulating the WebSocket handshake to exploit vulnerabilities](https://portswigger.net/web-security/websockets/lab-manipulating-handshake-to-exploit-vulnerabilities) | PRACTITIONER |
| DOM-based vulnerabilities | [DOM XSS using web messages and a JavaScript URL](https://portswigger.net/web-security/dom-based/controlling-the-web-message-source/lab-dom-xss-using-web-messages-and-a-javascript-url) | PRACTITIONER |
| Web cache poisoning | [Web cache poisoning with multiple headers](https://portswigger.net/web-security/web-cache-poisoning/exploiting-design-flaws/lab-web-cache-poisoning-with-multiple-headers) | PRACTITIONER |
| Information disclosure | [Information disclosure in version control history](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-in-version-control-history) | PRACTITIONER |
| OS command injection | [Blind OS command injection with output redirection](https://portswigger.net/web-security/os-command-injection/lab-blind-output-redirection) | PRACTITIONER |
| Essential skills | [Discovering vulnerabilities quickly with targeted scanning](https://portswigger.net/web-security/essential-skills/using-burp-scanner-during-manual-testing/lab-discovering-vulnerabilities-quickly-with-targeted-scanning) | PRACTITIONER |

## Alıştırmalar ve kapalı çözümler

1. Bir labı resmî çözümü izleyerek bitirdin, iki gün sonra aynı isteği hafızadan yolladın. Hangi öğrenme durumlarını kaydedersin; bağımsız aktarımı nasıl ölçersin?
2. Mystery uygulamasında üç hipotezin var: bozuk oturum, erişim denetimi ve encoding farkı. İlk bir dakikada hangisini hangi kontrolle ayırırsın?
3. Yukarıdaki deneme kartını dosya indirme akışı için doldur. Bir izinli ve bir reddedilmesi gereken nesneyle sınırlı kal.

<details><summary>Gerekçeli çözümler</summary>

1. İlk deneme `çözümle çalışıldı`; ikinci kayıt ezber tekrarını bildirir. Farklı lab veya değişmiş akışta neden-sonuç açıklaması, kontrol ve düzeltme üretmek ayrı kanıt olur. Hesapta solved işaretinin görünmesi bu ayrımı ortadan kaldırmaz.
2. Önce bilinen izinli işlemi geçerli oturumla yeniden kur. Baseline bile değişiyorsa erişim hipotezinin sonucu yorumlanamaz. Oturum sabitlenince nesne sahibi değiştirilir; encoding denemesi bundan ayrı tutulur.
3. Nesne A test kullanıcısına, B diğer sentetik kullanıcıya ait olsun. Metot, cookie ve endpoint aynı; sadece nesne kimliği değişsin. Beklenen A içeriğinin dönmesi, B içeriğinin dönmemesidir. 403 yerine 404 kullanılması tasarım kararı olabilir; asıl değişmez B verisinin ve yan etkisinin engellenmesidir.

</details>

## Doğrulama sınırı

Bu not kamu rehberleri ve katalog eşlemesine dayanır. Canlı practice, mystery veya sınav oturumu açılmadı; kullanıcıya ait lab başarısı gözlenmedi. Çalışma kartları bu eğitim için tasarlanmıştır.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/certification/how-to-prepare)
- [portswigger.net](https://portswigger.net/web-security/certification/practice-exam)
- [portswigger.net](https://portswigger.net/web-security/certification/exam-hints-and-guidance/retaking-your-exam)
- [portswigger.net](https://portswigger.net/web-security/certification/how-to-prepare/practitioner-labs-prep-step-one)
