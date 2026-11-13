---
id: ps-b98
title: DAST TOTP adımında tespit üretim ve oturum sürekliliği
tur: ders
seviye: orta
on_kosullar:
- B96
- B97
- RV12
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/totp-mfa
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B96](ps-b96.md), [B97](ps-b97.md), [RV12](../arastirmalar/ps-rv12.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST TOTP adımında tespit üretim ve oturum sürekliliği

## Hedef ve ön koşul

[B96 - Recorded login adımlarında selector önceliği ve tarayıcı durumunu ayırmak](ps-b96.md), [B97 - DAST status checker seçicisini oturum kanıtı olarak tasarlamak](ps-b97.md) ve [RV12 - Recorded Login Desteğinde WebAuthn TOTP ve Doğrulama Katmanları](../arastirmalar/ps-rv12.md) sonrasında bir TOTP adayının fark edilmesiyle geçerli giriş yapılmasını ayır. Cloud/Self-hosted güncel yapılandırması ele alınıyor; RV12 geçmiş sürüm değişimlerini anlatır. Gerçek MFA sırrı/QR görüntüsü kullanılmadı, kod üretilmedi, hesap ayarı değiştirilmedi.

## Sayısal alan tespiti bir aday üretir

DAST yapıştırılan script'te TOTP'ye benzeyen yazma adımlarını arar; altı rakam örnek bir sinyaldir. Tespit yapılandırma çağrısıdır, yöntemin uygulamada doğrulandığı sonucu değildir. [TOTP detection](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/totp-mfa#totp-detection).

Özgün formda bir altı haneli sipariş referansı, bir altı haneli MFA alanı bulunsun. Uzunluk özellikleri aynı olsa da işlevleri farklıdır. Deftere adımın bağlamını, hedef alanı ve beklenen sunucu kararını eklemek bu ikisini ayırır. Aday işaretinin çıkmaması da uygulamanın MFA kullanmadığına genel kanıt değildir; tespit belirli script şekline dayanır.

Eski kayıt tek kullanımlık sayıyı Type ile yeniden yazıyorsa o sayının gelecekte geçerli olduğu varsayılmaz. TOTP yapılandırması, sabit gözlemi her login için üretim bilgisine dönüştürür. Bu fark yalnız alan etiketini değiştirmek değil, tekrar oynatmada kullanılan verinin kaynağını değiştirmektir.

## Üretim sözleşmesi birkaç parametreden oluşur

QR ile içe alma veya manuel secret/algorithm/period/digits ayarı vardır. Belge varsayılanları SHA1, 30 saniye ve 6 hane olarak verir; uygulamanın değerleriyle eşleşmesi gerekir. [Manuel yapılandırma](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/totp-mfa#configuring-totp-manually).

Özgün modelde üç sütun tut: uygulamanın beklediği, DAST'a girilen, nasıl doğrulandığı. İki tarafın aynı hane sayısına sahip olması algorithm ve period'un da aynı olduğu anlamına gelmez. Varsayılanı kabul etmek, uygulamanın varsayılan kullandığını ölçmek değildir. Burada belirli algoritmanın kriptografik üstünlüğü veya bütün uygulamaların kabul penceresi hakkında sonuç üretmiyoruz.

QR görüntüsünü sıradan tanıtım resmi gibi düşünme: yapılandırma için kullanılan secret bilgisini taşıyan bir girdidir. Eğitim defterinde görüntü veya gerçek değer yerine “ayrı test hesabının güncel kayıt sürümü” etiketi yeterlidir. Kaynak ayrı tarama hesabı ve kurulum sırasında QR yakalamayı önerir; bütün uygulamaların aynı yeniden gösterme politikasına sahip olduğu varsayılmaz. [QR yolu](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/totp-mfa#uploading-a-qr-code).

## Kod ömrü istek hızıyla aynı ölçü değildir

Scanner, kod yenilenmeden tekrar kullanımını önlemek için login denemelerini yavaşlatır. TOTP sonrasında status checker yapılandırılması gerekir; checker tekrar login ihtiyacını azaltabilir. [Üretim zamanı](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/totp-mfa#configuring-totp-manually), [status checker](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/totp-mfa#configuring-the-status-checker).

Özgün zaman çizgisinde L1 login'i başarılı, uygulama oturumu bir süre kullanılabilir olsun. Her işlemden önce L2, L3 login'i istemek geçerli oturumu kullanmakla aynı yük değildir. Daha az login, daha az audit isteği veya daha az kapsam anlamına da gelmez; bunlar farklı sayaçlardır. B51'deki scan eşzamanlılığı, genel request throttling ve buradaki TOTP login temposu tek ayar olarak yorumlanmaz.

Status checker hatalı biçimde sürekli başarısız görünürse tekrar login davranışının nedeni gerçek oturum kaybı olmayabilir. Tersine yanlış olumlu işaret, oturum kapalı içeriğin devam etmesini maskeleyebilir. Bu nedenle TOTP ayrıntısı ile B97'nin ayırt edici kontrolü birlikte tasarlanır. Performansın iyileşmesi tek başına doğru hesapla çalışıldığını kanıtlamaz.

## Yenileme kaydında üç sürümü ayır

TOTP adımı düzenlenerek QR değiştirilebilir veya manuel alanlar güncellenebilir. [Güncelleme](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/totp-mfa#updating-your-totp-configuration). Bu işlem sunucudaki MFA kaydını kendiliğinden değiştirdiği anlamına gelmez.

Özgün envanter uygulamadaki MFA kaydı A2, DAST üretim ayarı T2, oturum kuralı P2 olarak tutulur. Uygulamada sır değişmiş ama DAST hâlâ T1 kullanıyorsa görsel script sırası aynı olsa da giriş davranışı değişebilir. “Script değişmedi” cümlesi dış kimlik durumunun da değişmediğini söylemez. Kontrol planı bu üç sürümün eşleşmesini sorgular; bu notta hiçbir gerçek tekrar oynatma yapılmadı.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. TOTP detected çıktı. MFA doğrulandı mı? Hayır; script şekli aday üretmiştir. Alanın amacı ve üretim ayarı ayrı incelenir.
2. Her iki tarafta 6 hane var. Diğer parametreler önemsiz mi? Hayır; üretim sözleşmesinin yalnız bir boyutu eşleşmiştir.
3. A2/T1/P2 durumunu tabloya yazıp ilk araştırma sorusunu ekle. Uygulamadaki kayıtla DAST secret/parametre sürümü uyumlu mu? Otomatik olarak bekleme süresini artırmak bu uyuşmazlığı çözmez.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Configuring TOTP MFA](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/totp-mfa)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/totp-mfa)
