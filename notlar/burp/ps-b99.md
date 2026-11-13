---
id: ps-b99
title: DAST WebAuthn kaydında credential kökeni ve yaşam döngüsü
tur: ders
seviye: orta
on_kosullar:
- B28
- B96
- RV12
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/webauthn
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B28](ps-b28.md), [B96](ps-b96.md), [RV12](../arastirmalar/ps-rv12.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST WebAuthn kaydında credential kökeni ve yaşam döngüsü

## Hedef ve ön koşul

[B28 - Recorded login tekrarını ve başarısız authenticated kapsamı teşhis etmek](ps-b28.md), [B96 - Recorded login adımlarında selector önceliği ve tarayıcı durumunu ayırmak](ps-b96.md) ve [RV12 - Recorded Login Desteğinde WebAuthn TOTP ve Doğrulama Katmanları](../arastirmalar/ps-rv12.md) sonrasında passkey destek beyanını donanımın veya hesabın gerçekten sınandığı iddiasına dönüştürmeden okuyabil. DAST Cloud/Self-hosted belgeleri kullanıldı. Recorder kurulmadı, credential oluşturulmadı/içe alınmadı; hiçbir biyometrik veya gerçek anahtar verisi işlendiği iddia edilmiyor.

## Standart akış desteği donanımı sınamak değildir

DAST, standart WebAuthn kullanan login'i simüle edebilir. Belge standart dışı veya belirli donanıma bağlı akışlar için destek sınırı koyar. [WebAuthn desteği](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/webauthn).

Özgün test matrisi iki ayrı sorudan oluşsun: uygulama kimlik doğrulama protokolü üzerinden giriş yapabiliyor mu; belirli kullanıcının fiziksel cihazı ve yerel doğrulama deneyimi doğru çalışıyor mu? Otomatik login'in olumlu sonucu ikinci soruyu bütünüyle cevaplamaz. Parmak izi okuyucunun dayanıklılığı, gerçek cihazdaki PIN davranışı veya kullanıcı hareketinin niteliği bu dersin konusu ve kanıtı değildir.

Benzer şekilde kayıtlı login'in çalışması phishing direnci, recovery ve hesap ekleme gibi bütün kimlik yaşam döngüsünün test edildiği anlamına gelmez. Tarama için oturum elde etmek ile kimlik sisteminin güvenliğini kapsamlı doğrulamak ayrı hedeflerdir. Bu ayrım destek tablosundaki “WebAuthn” kelimesine taşıyamayacağı bir kanıt yüklemeyi önler.

## Recorder kökeni olan credential ayrı bir girdidir

Kullanılacak passkey, Login Recorder tarafından yakalanmış olmalıdır; önceden yakalanıp dışa aktarılmış kayıt içe alınabilir. Uygulamadaki herhangi bir mevcut passkey'in doğrudan kullanılabildiği varsayılmaz. [Yakalama](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/webauthn#capturing-a-new-passkey), [içe alma](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/webauthn#importing-a-passkey).

Özgün envanterde C1 gerçek kullanıcının cihazındaki credential, C2 Recorder kökenli eğitim credential'ı olsun. Aynı hesap adına bağlı olmaları aynı saklama/aktarım yolu bulunduğunu göstermez. “Hesapta passkey var” tek başına otomasyonun kullanacağı malzemenin hazır olduğunu kanıtlamaz. Kayıt kökeni, hangi hesapla eşleştiği ve hangi script'e bağlandığı ayrı etiketlenir.

Bu not özel anahtarın belirli bir dosya şemasını veya bütün üretici cihazlarından export edilebildiğini iddia etmez; kaynak böyle evrensel bir sözleşme vermiyor. Gerçek credential yerine çizimde C1/C2 etiketleri kullanmak öğretim için yeterlidir. Kimlik malzemesi kasaya örnek veri diye kopyalanmaz.

## Yerel oturum ile sunucu kaydının ömrü farklıdır

Recorder passkey'leri oturumlar arasında saklamaz; tekrar kullanım için tarayıcı kapanmadan export gerekir. Uygulama/kimlik sağlayıcıdaki karşılık silinmemelidir, çünkü otomatik login o kayıtla çalışır. [Yaşam döngüsü](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/webauthn#capturing-a-new-passkey).

Özgün durum tablosu:

| Recorder tarafı | Uygulama tarafı | Araştırılacak durum |
|---|---|---|
| Eğitim kaydı mevcut | Eşleşen credential mevcut | Temel eşleşme adayı |
| Oturum kapandı, export yok | Credential mevcut | Yerel yeniden kullanım girdisi eksik |
| Export mevcut | Credential kaldırılmış | Eski yerel veri sunucu kabulünü sağlamaz |
| Başka hesaba ait export | Beklenen hesap farklı | Kimlik eşleşmesi yanlış |

Bu satırlar çalıştırılmış ürün çıktıları değildir. Yine de bir login arızasında hangi nesnenin ömrüne bakılması gerektiğini gösterir. Script dosyasının durması tek başına sunucu credential'ının durduğunu; sunucu kaydının durması da yerel import girdisinin mevcut olduğunu kanıtlamaz.

## Yapılandırma satırını olay sırası sanma

B96'daki WebAuthn configuration satırı başta görünür; kullanıcı akışında passkey daha sonra kullanılabilir. Özgün zaman çizgisini “yapılandırma var” ve “kimlik etkileşimi gerçekleşti” olarak iki katmanda çiz. Yalnız script'teki konumdan gerçek authentication zamanını hesaplama.

Replay değerlendirmesi ayrıca B97'nin oturum işaretine bağlanır. Doğru credential kaynağı bulunmuş olsa bile hedef sayfa, hesap yetkisi ve son doğrulama işareti ayrı koşullardır. RV12'deki sürüm desteği tarihsel bir başlangıç noktasıdır; kurulu ürünün sürümü bilinmeden yerel başarı sonucu çıkarılmaz.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Uygulamada bir passkey var. Recorder otomatik kullanabilir mi? Kaynak Recorder yakalama/export kökenini şart koşar; yalnız sunucu kaydı yeterli değildir.
2. Login simülasyonu başarılıysa fiziksel biyometrik cihaz test edildi mi? Hayır; ürün akışı ile gerçek donanımın tüm davranışı ayrı kapsamdır.
3. Tabloya “script var, tarayıcı kapandı, export yok” olayını yerleştir. Sunucu kaydı dursa da yerel tekrar kullanım girdisi eksik olabilir; bütün credential'ları silmek gibi ilgisiz bir düzeltme çıkarılmaz.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [WebAuthn passkeys in recorded logins](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/webauthn)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/webauthn)
