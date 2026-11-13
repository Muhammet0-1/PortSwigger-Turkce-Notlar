---
id: ps-rv05
title: Proxy İstisnası Auth Katmanı ve Sertifika Geçişini Sürümlerle Ayırmak
tur: ders
seviye: orta
on_kosullar:
- B48
- B16
- B15
- RV01
kaynaklar:
- https://portswigger.net/burp/releases/dast-2026-6
- https://portswigger.net/burp/releases/dast-2026-5-2
- https://portswigger.net/burp/releases/dast-2026-5-1
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: DAST 2026.5.1, 2026.5.2, 2026.6 — Stable; 21 Mayıs–16 Haziran 2026
edition: DAST; dağıtım ve bağlantı ayağı metinde ayrılır
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B48](../burp/ps-b48.md), [B16](../burp/ps-b16.md), [B15](../burp/ps-b15.md), [RV01](ps-rv01.md)

**Seviye:** orta  
**Edition:** DAST; dağıtım ve bağlantı ayağı metinde ayrılır  
**Ürün sürümü:** DAST 2026.5.1, 2026.5.2, 2026.6 — Stable; 21 Mayıs–16 Haziran 2026  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Proxy İstisnası Auth Katmanı ve Sertifika Geçişini Sürümlerle Ayırmak

## Hedef ve değişim zinciri

[DAST dağıtımında yönetim sunucusu ile tarama konumunu ayırmak](../burp/ps-b48.md) yönetim ve tarama konumunu, [TLS sertifika rollerini ve güven deposunu ayırmak](../burp/ps-b16.md) sertifika rollerini açıklar. Bu ders iki ay sonra aynı isimli ayarların aynı kapsamı taşıdığını varsaymak yerine, DAST'ın Mayıs–Haziran 2026 değişimlerini karşılaştırır. [Sürüm Kanalı Paket Runtimeı ve Yapılandırma Davranışını Ayırmak](ps-rv01.md) sürüm kaydı için temel çerçevedir.

| Kayıt ve kanal | Tarihli değişim | Yanlış birleştirme |
|---|---|---|
| [DAST 2026.5.1](https://portswigger.net/burp/releases/dast-2026-5-1) — Stable, 21 Mayıs | Sistem dış proxy için doğrudan bağlanacak host listesi | Her scan isteğinin rotası bu listededir |
| [DAST 2026.5.2](https://portswigger.net/burp/releases/dast-2026-5-2) — Stable, 8 Haziran | NTLM seçeneklerinin site/upstream ayarlarına taşınması | API tanımındaki her auth şeması desteklenir |
| [DAST 2026.6](https://portswigger.net/burp/releases/dast-2026-6) — Stable, 16 Haziran | Proxy istisnasına wildcard ve IP adresi kabulü | İstisna DNS'in çözdüğü bütün adreslere uygulanır |

## Önce bağlantının sahibini belirle

2026.5.1 sistem düzeyindeki dış proxy üzerinden lisans/güncelleme erişimini sürdürürken iç entegrasyonlara doğrudan gitmeyi mümkün kılan listeyi ekler. Bu, tarayıcı→Burp listener veya scanner→hedef upstream yapılandırmasıyla aynı bağlantı değildir. [Upstream SOCKS DNS ve timeout yolunu ayırmak](../burp/ps-b15.md) diğer yönleri açıklar.

Özgün okul modelinde yönetim sunucusu dışarıdaki güncelleme servisine, içerideki iş takip servisine ve tarama workerına ayrı bağlantılar kuruyor olsun. Tek bir “proxy çalıştı” sonucu bu üç yolu doğrulamaz. Tasarım defterine bağlantıyı başlatan bileşen, hedef host, proxy kararı ve beklenen kanıt yazılır. Bağlantı başarısı, hedefte hangi hesapla işlem yapılabildiğini ayrıca açıklamaz.

Bu ayrım hata yerini daraltır. Dashboarda ulaşabilmek, iç entegrasyona giden yönetim trafiğinin yolunu göstermez. Bir scanin hedefe ulaşması da lisans trafiğinin aynı rotayı izlediği anlamına gelmez. Gözlenen bir hataya bütün proxyleri kapatarak cevap vermek farklı çalışma koşullarını birbirine karıştırır; bu derste böyle bir ayar değişikliği önerilmez veya uygulanmaz.

## Host eşlemesi DNS sonucu değildir

2026.6 başta wildcard içeren host girdileri ile IPv4/IPv6 girdilerini kabul eder ve eşlemenin çözümlenen IP yerine host üstünden yapıldığını açıklar. Bu cümle yalnız listedeki eşleşme nesnesini tanımlar; bütün DNS ve adres normalizasyonu uç durumlarını belgelemez.

Özgün masa başı çizelgesinde `kitap.lab.example` hostunu H, onun o anda çözümlendiği adresi A olarak etiketle. Host girdisi H olan iki bağlantı farklı günlerde A ve B adreslerine çözülse bile host alanı aynıdır. Tersine iki host aynı A adresine çözülse de isimleri farklıdır. Bu modelde “aynı IP” ile “aynı host kuralı” eşdeğer değildir. Kaynakta açıklanmayan büyük/küçük harf, sondaki nokta, apex ve wildcard ayrıntılarını kesin ürün kuralı diye ekleme.

Kayıtta H'nin yazılı biçimi ile gözlenen rota ayrı tutulur. Böylece DNS değişimi yüzünden erişilemeyen entegrasyonu, istisna kuralının hiç eşleşmemesiyle karıştırmayız. Bu ders DNS çözümlemesi veya dış bağlantı yapmadı; H/A/B birer semboldür.

## Aynı NTLM adı farklı ayar yüzeylerinde bulunabilir

2026.5.2, NTLM v1/v2 credentialları için Negotiate auth scheme ve SPNEGO encoding seçeneklerini site ve upstream proxy ayarlarına ekler; scan configte zaten bulunan seçeneklerle hizalar. [DAST Sürümünde API Tanımı Auth Desteği ve Tarama Kapsamı](ps-rv03.md) ise 2026.10.3 API tanımı ekranında adı listelenen fakat scan desteği olmayan şemaları anlatır. İki kayıt aynı nesnenin desteği hakkında konuşmadığından otomatik çelişki değildir.

Özgün kimlik çiziminde proxy için P, uygulama için U kimliği olsun. P ile taşıma geçidinden geçmek, U'nun uygulama işlevine yetkili olduğunu göstermez. Ayarın adı tek başına hangi endpoint ve kimlik doğrulama katmanında kullanıldığını söylemez. İnceleme alanları ürün, sürüm, ayar yüzeyi, bağlantı ayağı ve kimlik rolüdür. Gerçek credential değeri bu deftere girmez.

## Sertifika yüklemede doğrulama ve değiştirme ayrı adımlar

2026.5.1 geçersiz `.p12` yüklemesinde mevcut instance sertifikasının doğrulama başarılı olana kadar korunmasını bildirir. 2026.6 ise scan confige eklenen geçersiz client PKCS#12 dosyasına belirgin hata ve fazla büyük dosyaya yükleme öncesi ret ekler. Bunları tek bir “TLS düzeldi” sonucu olarak yazmak sertifika rollerini kaybettirir.

Özgün geçiş modeli: etkin değer E, aday C olsun. `aday alındı`→`aday doğrulandı`→`etkin değer değişti` ayrı durumlar olarak kaydedilir. C reddedildiğinde E korunuyorsa başarısız deneme hizmetin yapılandırmasını değiştirmemelidir. Bu model kaynağın instance davranışını açıklamak içindir; ürünün dahili transaction veya dosya sistemi implementasyonu hakkında iddia değildir. Client sertifikası için aynı iç işlem ayrıntısı kaynakta verilmediğinden genellenmez.

## Alıştırmalar

> **Question:** 1. İki host aynı IPye çözülüyor; proxy istisnası ikisine de uygulanır mı?
> Kaynağın host eşlemesi beyanından bu sonuç çıkmaz. Girdideki host ile kuralın kapsamı değerlendirilmelidir; DNS eşitliği yeterli değildir.

> **Question:** 2. NTLM site ayarında var, API şema importu kesin destekler mi?
> Hayır. Credential ayarı ve import edilen tanımdaki auth desteği farklı yüzeylerdir. Ürün/sürüm/bağlantı ayağı kaydı gerekir.

> **Question:** 3. Geçersiz instance sertifikası reddedildi; etkin sertifika ne olmalı?
> 2026.5.1 beyanı eski değerin doğrulama başarılı olana kadar kalmasıdır. Yalnız hata mesajı, gerçek ortamda etkin değerin korunmasını ölçmüş olduğumuz anlamına gelmez.

## Kaynak ve doğrulama sınırı

30 Ekim 2026 tarihinde belirtilen kamu sürüm gövdeleri gerçekten okundu. Bağlı ürün belgeleri, Chromium notları, paketler ve kurulum dosyaları bu partide okunmuş/kurulmuş sayılmadı. Örnekler özgün masa başı modelleridir; ürün çıktısı veya çalıştırılmış regresyon testi değildir. Burp/DAST açılmadı, tarama veya login yapılmadı, yapılandırma değiştirilmedi. Kullanıcının kurulu sürümü, lisansı, hesabı ve öğrenme durumu bilinmiyor. Sayfanın anonim indirme arayüzü bu durumların kanıtı değildir.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-6)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-5-2)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-5-1)
