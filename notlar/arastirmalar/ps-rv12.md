---
id: ps-rv12
title: Recorded Login Desteğinde WebAuthn TOTP ve Doğrulama Katmanları
tur: ders
seviye: orta
on_kosullar:
- B27
- B28
- B79
kaynaklar:
- https://portswigger.net/burp/releases/dast-2026-3
- https://portswigger.net/burp/releases/dast-2026-8
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: DAST 2026.3 Stable — 7 Nisan; 2026.8 Stable — 5 Ağustos 2026
edition: DAST recorded login desteği; özel donanım ve akış sınırları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B27](../burp/ps-b27.md), [B28](../burp/ps-b28.md), [B79](../burp/ps-b79.md)

**Seviye:** orta  
**Edition:** DAST recorded login desteği; özel donanım ve akış sınırları metinde  
**Ürün sürümü:** DAST 2026.3 Stable — 7 Nisan; 2026.8 Stable — 5 Ağustos 2026  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Recorded Login Desteğinde WebAuthn TOTP ve Doğrulama Katmanları

## Hedef ve önceki ders

[Authenticated scan içinde kimliği yolu ve token ömrünü korumak](../burp/ps-b27.md) authenticated scanin doğru kimlikte kalmasını, [Recorded login tekrarını ve başarısız authenticated kapsamı teşhis etmek](../burp/ps-b28.md) recorded login tekrarının kanıtını açıklar. Bu ders DAST 2026.3'te gelen WebAuthn/TOTP desteğini, daha sonra 2026.8'de bildirilen TOTP doğrulama tutarlılığıyla karşılaştırır. Bir desteğin duyurulması ile her uygulama akışının desteklenmesi ayrı iddialardır.

## WebAuthn destek sınırı

[DAST 2026.3 Stable](https://portswigger.net/burp/releases/dast-2026-3) 7 Nisan gövdesi recorded passkey loginlerinde scannerın WebAuthn adımlarını simüle ettiğini, fiziksel biyometrik sensör veya güvenlik anahtarı gerektirmediğini açıklar. Destek WebAuthn standardını uygulayan akışlarla sınırlıdır; özel donanım modellerine bağlı veya WebAuthn olmayan yöntemler desteklenmeyebilir.

Bu beyan kullanıcının biyometrisinin kopyalandığı, gerçek donanımın bütün güven özelliklerinin test edildiği veya MFA'nın kaldırıldığı anlamına gelmez. Özgün eğitim modelinde uygulama girişi, test istemcisinin desteklediği protokol ve gerçek son kullanıcı cihazı üç farklı nesnedir. Birinci ile ikinci arasındaki uyumluluk üçüncünün fiziksel güvenliğine ilişkin ölçüm değildir.

Masa başı destek matrisi:

| Akış tanımı | Kaynaktan çıkarılabilen | Çıkarılamayan |
|---|---|---|
| WebAuthn kullanan kayıtlı giriş | Destek beyanının aday kapsamı | Bu uygulama kesin başarılı olur |
| Özel cihaz modeline bağımlı adım | Destek sınırı açık | Aynı etiketle otomatik kapsanır |
| Sadece “MFA var” açıklaması | Mekanizma henüz bilinmiyor | WebAuthn veya TOTP olduğu |
| Başarılı login görüntüsü | Belirli anın gözlemi | Bütün oturum ve rol kapsamı |

Tablo cihaz kullanımı veya güvenlik anahtarı emülasyon kodu sağlamaz; yanlış genellemeyi önlemek için tasarlanmıştır. Hiçbir kullanıcı cihazına, hesaba veya kimlik bilgisine erişilmedi.

## TOTP kaydı ve status checker aynı akışın iki kullanımıdır

2026.3 TOTP içeren kayıtlı loginin algılanmasını, QR görüntüsü veya elle yapılandırmayı ve scan sırasında kod üretimini anlatır; status checkerın da TOTP için yapılandırılmasını ister. QR veya secret içeriği bu çalışma için alınmadı. Burada TOTP üreticisi yazılmıyor.

Özgün akış modelinde login L oturumu kuruyor, kontrol C daha sonra bu oturumun hâlâ geçerli olup olmadığını değerlendiriyor olsun. L'nin gereken bilgiyi alması C'nin de doğru biçimde yapılandırıldığını göstermez. Sonraki kontrolde farklı MFA beklentisi varsa “ilk giriş geçti” cümlesi uzun işin doğru kimlikle sürdüğünü kanıtlamaz. [DAST pre scan kontrolünde erişim giriş ve kapsam kanıtını ayırmak](../burp/ps-b79.md) tek pre-scan gözleminin sınırını açıklar.

Başarı ölçütünü yalnız altı haneli görünen bir dizgenin varlığına indirgememek gerekir. Bu görünüm, parametrelerin doğru yorumlandığını, beklenen hesaba bağlı olduğunu veya uygulamanın kabul ettiğini söylemez. Özgün defterde secret yerine S-etiketi, kullanıcı yerine A-rolü ve doğrulama sonucu ayrı tutulur. Böylece sır saklamadan hangi bağın henüz gösterilmediğini ifade edebiliriz.

## Üretici ile tüketici aynı geçerlilik kuralını kullanmalı

Önceki partide okunan [DAST 2026.8](https://portswigger.net/burp/releases/dast-2026-8) 5 Ağustos Stable gövdesi, recorded-login editörünün kabul edip kod üretebildiği bir TOTP secretının scanner tarafından geçersiz sayılabilmesini düzelttiğini bildirir. Bu, biçimsel kabul, kod görünümü ve çalışma kabulünün farklı doğrulama katmanları olduğunu gösterir. Release hangi bozuk değerleri veya parsing algoritmasını kullandığını açıklamaz.

Özgün ve ürün implementasyonu olmayan sözleşme:

```text
P = editörün kabul ettiği yapılandırmalar
C = çalışma bileşeninin kabul ettiği yapılandırmalar
P içindeki bir örneğin C dışında kalması → sınırlar arasında tutarsız kabul
```

Bu sembolik model, gerçek secret örnekleri olmadan sorunu öğretir. Editörün kabulünü tek doğruluk ölçütü yaparsak hata geç ortaya çıkar. Yalnız çalışma hatasını görmek de credentialın kullanıcı tarafından yanlış girildiğini kesinleştirmez; iki katmanın kabul sözleşmesi farklı olabilir. Düzeltme beyanı eski üretilmiş kayıtların tümünün onarıldığını söylemez; kaynağın ötesine geçilmez.

## Kimlik ve kapsam sonucu ayrı kalır

Özgün senaryoda A okuyucu hesabının login kontrolü başarılı, fakat planlanan düzenleme alanı bu role kapalı olsun. MFA desteği var diye düzenleme alanının audit edildiği yazılmaz. Diğer senaryoda rol doğru fakat oturum kontrolü tamamlanamıyor; elde edilen genel sayfa doğru kimliğin kanıtı sayılmaz.

Bu iki olasılığı “MFA başarısız” tek etiketine toplamak teşhisi zorlaştırır. Kayıt sırası mekanizma, destek sınırı, login sonucu, kontrol sonucu, aktör ve erişilen işlev şeklindedir. Gerçek uygulamada bunları kanıtlamak yeni ve yetkili etkileşim ister; bu ders yalnız modeli açıklar. Kullanıcının Academy hesabı veya lab çözüm durumu hakkında sonuç çıkarılmaz.

## Alıştırmalar

> **Question:** 1. Uygulama “biyometrik giriş” diyor; bu release ile kesin kapsanır mı?
> Hayır. Alt mekanizma ve özel donanım bağımlılığı bilinmelidir. Kaynak WebAuthn koşulunu açıkça sınırlar.

> **Question:** 2. Editör bir kod gösterdi. Scannerın aynı ayarı kabul ettiği kanıtlandı mı?
> Hayır. 2026.8 düzeltmesi bu iki kabul katmanının ayrışabildiğini gösterir. Görünüm ile çalışma sonucu ayrı kaydedilir.

> **Question:** 3. Login A ile geçti, status checker ayarı belirsiz. Bütün scan kimlikli mi?
> Söylenemez. İlk giriş, sonraki oturum kontrolü ve erişilen rol kapsamı farklı gözlemlerdir. Açık katman tamamlandı sayılmaz.

## Okuma ve doğrulama sınırı

30 Ekim 2026 tarihinde belirtilen resmî release gövdeleri okundu. Kaynağın yayımlanma tarihi ile bu okuma tarihi farklıdır. Bağlı paket, browser notu, API veya kurulum rehberi bu partide okunmuş/çalıştırılmış sayılmadı. Özgün senaryolar açıklama amaçlıdır; runtime deneyi, Burp kurulumu, extension yükleme, tarama veya gerçek login yok. Kullanıcının kurulu sürümü, editionı, lisansı ve hesap durumu bilinmiyor. Anonim indirme ekranının lisans mesajı kullanıcı durumuna aktarılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-3)
- [portswigger.net](https://portswigger.net/burp/releases/dast-2026-8)
