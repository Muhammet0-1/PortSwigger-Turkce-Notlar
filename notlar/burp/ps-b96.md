---
id: ps-b96
title: Recorded login adımlarında selector önceliği ve tarayıcı durumunu ayırmak
tur: ders
seviye: orta
on_kosullar:
- B28
- PF05
- B49
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/managing-recorded-login-steps
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B28](ps-b28.md), [PF05](../temeller/ps-pf05.md), [B49](ps-b49.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Recorded login adımlarında selector önceliği ve tarayıcı durumunu ayırmak

## Hedef ve ön koşul

[B28 - Recorded login tekrarını ve başarısız authenticated kapsamı teşhis etmek](ps-b28.md), [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) ve [B49 - DAST kullanıcı grup rol ve site izinlerini birlikte modellemek](ps-b49.md) sonrasında bir login adımının hedef öğesini, eylemini ve beklenen tarayıcı etkisini ayrı okuyabil. DAST Cloud/Self-hosted için güncel adım editörü incelendi. Bu notta login kaydedilmedi veya tekrar oynatılmadı; aşağıdaki adlar ve akışlar özgün eğitim modelidir.

## Adım eylemi ile durum değişimi ayrı alanlardır

Steps görünümü JSON script'in eylemlerini gösterir. Navigate, Click, Type, Wait, Key press ve TOTP farklı işlerdir; Wait süresi milisaniyedir. WebAuthn configuration ilk satırda gösterilir ve düzenlenemez; bu, passkey'in akışta ilk kullanıldığı anlamına gelmez. [Adım türleri](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/managing-recorded-login-steps#step-types).

Özgün sıra: giriş sayfasına git, kullanıcı alanını doldur, devam düğmesine bas, ikinci sayfada onayla. Her satır için “önce hangi sayfa/tab açıktı, hangi öğe hedeflendi, sonra ne bekleniyor?” sorularını yaz. Click satırının başarıyla yürütülmesi hedef uygulamanın doğru hesabı kabul ettiğini göstermez. Araç etkileşimi, uygulama geçişi ve oturum doğrulaması farklı gözlemlerdir.

Sıraya bekleme eklemek bir nedeni düzeltmekle aynı değildir. Doğru öğe geç yükleniyorsa zamanlama araştırması anlamlıdır; selector başka bir öğeye işaret ediyorsa uzun bekleme yanlış seçimi doğru yapmaz. Bu not sabit beklemeyi ürünün bütün zamanlama sorunlarına çözüm olarak sunmaz.

## Birden fazla selector kesişim koşulu değildir

Editör tür başına en çok bir selector alır. Belgelenen öncelik ID, Link href, Name, Aria label, Class name, Text content, Text nodes, XPath sırasıdır. Bu listeyi bütün selector'ların aynı anda sağlanması gereken AND koşulu gibi yorumlama. [Selector türleri](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/managing-recorded-login-steps#selector-types).

Özgün formun yeni sürümünde eski ID başka düğmeye verilmiş, görünür metin beklenen düğmede kalmış olsun. İki locator yazmak hedefin otomatik doğrulandığı anlamına gelmez; öncelikli locator'ın hangi öğeyi tanımladığı da incelenir. Kaynak her başarısızlığın hangi iç fallback algoritmasıyla işlendiğini ayrıntılandırmıyor. Bu nedenle belirli bir hata sonrası kesin olarak ikinci locator'a geçileceğini varsaymıyoruz.

Selector defterine dört sütun koy: tür, değer, beklenen öğe, o değerin sayfadaki ayırt ediciliği. Aynı CSS sınıfı birkaç düğmede bulunuyorsa sınıf adı görünüşü anlatabilir, kimliği değil. Görünür yazının dil değişiminde farklılaşması da locator'ın işlevden bağımsız olmadığını gösterir. Amaç her zaman en karmaşık XPath'i yazmak değil, doğru öğeyle bağını açıklayabilmektir.

## Gezinti ve sekme etkisini açık modelle

Browser settings yeni sekme açma, sekme kapatma ve URL gezintisini belirtir; birden fazla seçenek birlikte olabilir. Shadow parent, shadow DOM içindeki öğenin bulunma bağlamını ele alır. [Tarayıcı etkisi](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/managing-recorded-login-steps#browser-settings), [shadow bağlamı](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/managing-recorded-login-steps#shadow-parent).

Özgün örnekte devam düğmesi SSO penceresini yeni sekmede açsın. Takip eden Type adımı eski sekmede düşünülmüşse doğru selector değeri bile doğru bağlamda aranmayabilir. Durum defterinde sekme kimliği ve beklenen sayfa birbirinden ayrılır. Shadow DOM da aynı soruyu öğe ağacı düzeyinde sorar: doğru isim, doğru arama bağlamı olmadan yeterli değildir. Her özel HTML etiketi bulunduğunda otomatik olarak bu ayarın gerekli olduğu sonucunu çıkarmayız; gerçek bileşen yapısı gerekir.

## Dar düzenleme sonrası bütün zincirin sözleşmesi korunmalı

Adım ekleme, düzenleme veya silme için site login'ini görme ve düzenleme izinleri gerekir. [Düzenleme](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/managing-recorded-login-steps#editing-a-step). Bir satırın kaydedilebilmesi sonraki satırların hâlâ doğru bağlamda olduğunun kanıtı değildir.

Özgün inceleme planında değişen satırı işaretle, hemen önceki durumu ve hemen sonraki beklentiyi yeniden yaz. Örneğin yönlendirme adımını kaldırdıysan sonraki alanın hâlâ aynı sayfada olduğunu varsayma. Yetkili ürün doğrulaması daha sonra ayrı kayıt gerektirir; bu ders yalnız yapılacak kontrolün mantığını oluşturdu.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. ID ve XPath aynı adımda var. İki koşulun kesişimi mi? Kaynak öncelik sırası tanımlar; bunu AND filtresi diye okumak yanlış hedef güveni verir.
2. WebAuthn configuration ilk satırda. Passkey ilk kullanıcı etkileşimi mi? Hayır; bu yapılandırma gösterimidir, akış zamanı değildir.
3. Yeni sekme açan sentetik düğme için önce/eylem/sonra tablosu yaz. Önce giriş sekmesi, eylem Click, sonra ayrı SSO sekmesi; sonraki Type'ın hangi bağlama ait olduğunu ekle. Böylece selector hatasıyla sekme hatası ayrılır.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Managing steps in a recorded login](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/managing-recorded-login-steps)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/configure-authentication/managing-recorded-login-steps)
