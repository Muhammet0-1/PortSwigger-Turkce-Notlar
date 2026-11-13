---
id: ps-sefd4fb55df4c
title: Session Dışı Cookie'ye Bağlı Token ve Cookie Yerleştirme Zinciri Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A16-03
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-tied-to-non-session-cookie
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A16-03](../academy/ps-a16-03.md), [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Session Dışı Cookie'ye Bağlı Token ve Cookie Yerleştirme Zinciri Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-tied-to-non-session-cookie) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Token session kimliğine değil ayrı `csrfKey` cookie'sine bağlanır. Arama yanıtına yansıyan header, kurban tarayıcısına saldırganın bildiği çiftin cookie kısmını yerleştirmek için ikinci kusur sağlar.

## Kamu çözümünün açıklamalı akışı

1. Normal e-posta işleminde `session`, `csrfKey` ve `csrf` rollerinin ayrı ret/kabul davranışı ölçülür.
2. LAB_ACCOUNT_A'nın taze csrfKey+token çifti, LAB_ACCOUNT_B sessionı korunarak B isteğine taşınır; kaynak bunu kabul edilen eşleşme olarak gösterir.
3. Korunmayan arama yanıtında kullanıcı girdisinin Set-Cookie alanına yansıması incelenir; LAB_COOKIE_SETUP sembolü yalnız bu yerleştirme önkoşulunu temsil eder.
4. Dış sayfa önce LAB_COOKIE_SETUP isteğini tetikler, sonra `csrf` tokenlı e-posta formunu gönderir; browser request sırası ve son state ayrı doğrulanmalıdır.
5. Resmî çözüm kullanılmamış LAB_FINAL_EMAIL ile teslim ve tamamlanma işaretiyle biter; burada fiilen yapılmadı.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Başka oturumda çiftin kabulü tek başına kurban cookie'sini denetlemeyi kanıtlamaz. Header yansımasının varlığı cookie'nin browser tarafından kabul edildiğini kanıtlamaz; domain/path/SameSite/Secure ve gönderim sırası görülür. Oturum cookie'si değişirse test artık aynı kimlikte değildir.

## Yanlış pozitif ve alternatif açıklamalar

Çapraz hesap token+csrfKey kabulü, kurban browserında cookie yerleştirmeyi tek başına kanıtlamaz.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Tokenı doğrudan sessiona bağla; arama girdisinin response headerlarını değiştirmesini engelle, CR/LF ve Set-Cookie üretimini güvenli API'den yönet; cookie kapsamını daralt.

## Yeniden test sınırı

Düzeltmeden sonra aynı akışta başlangıç ve etkiyi yeniden karşılaştır; geçmiş kaynak çözümü gerçek regresyon sonucu değildir.

## Alıştırmanın gerekçeli cevabı

A sessionı/B sessionı ile A csrfKey+token/B csrfKey+token dört hücresini kur; cookie yerleştirme olanağı yoksa etkinin neden eksik kaldığını yaz.

Bu zincirde iki bağımsız kapı vardır: (1) `csrfKey`+`csrf` çifti sessiondan bağımsız kabul edilir, (2) arama yanıtı kurban tarayıcısında uygun cookie'yi yerleştirebilir. Yalnız birinci kapı sunucu tasarım kusurunu, iki kapı ve son e-posta birlikte browser CSRF zincirini gösterir. Resmî kaynakta header enjeksiyonu için somut kod vardır; burada yalnız LAB_COOKIE_SETUP sembolü kullanıldı ve çalıştırılmadı.

## Tamamlanma ve araç koşulu

LAB_ACCOUNT_A içindeki `csrfKey`+`csrf` çiftinin LAB_ACCOUNT_B sessionında kabul edildiğini ve arama yanıtındaki cookie yerleştirme kusurunun ayrı önkoşul olduğunu açıklamak.

Cookie değerleri, iki eğitim hesabının parolaları, geçici lab hostu ve header enjeksiyon dizisi saklanmadı.

İlgili dersler: [A16-03 - CSRF Token Kontrolü Oturum Bağı ve Cookie Tuzakları](../academy/ps-a16-03.md) · [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Resmî PortSwigger kamu lab açıklaması ve Solution akışı okunarak özgün Türkçe sentezlendi. Canlı lab başlatma, login, exploit teslimi, Collaborator/OAST veya kurban etkileşimi yapılmadı; lab çözülmüş sayılmaz. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-tied-to-non-session-cookie)
