---
id: ps-b01
title: Ürün edition ve çalışma bağlamını seçmek
tur: ders
seviye: orta
on_kosullar:
- PF01
kaynaklar:
- https://portswigger.net/burp/documentation/desktop
- https://portswigger.net/burp/documentation/dast
- https://portswigger.net/burp/documentation/ai-features
- https://portswigger.net/burp/documentation/desktop/projects
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Community / Professional / DAST; özellik bazında değişir
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](../temeller/ps-pf01.md)

**Seviye:** orta  
**Edition:** Community / Professional / DAST; özellik bazında değişir  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Ürün edition ve çalışma bağlamını seçmek

## Hedef ve ön bilgiler

Bu dersin sonunda “Burp var mı?” sorusunu araç, lisans, proje ve veri ihtiyacına ayırabileceksin. HTTP isteği ile yanıtın rolünü bilmek yeterli; otomatik tarama deneyimi gerekmiyor. Başlangıçta iki bilgi ayrı kaydedilir: **makinede gerçekten gözlenen sürüm/edition** ve **okunan belgenin tarihi**. Bu ders ikinci bilgiyi doğrular.

## Ürün ile görev arasındaki ilişki

Community ve Professional masaüstü çalışma ortamlarıdır. DAST ise kullanıcı, site ve scan yönetimiyle otomasyonu ekip iş akışına taşır. Professional lisansı DAST hesabı oluşturmaz. AI özelliklerinin erişimi de ayrıca değerlendirilir. [DAST genel bakışı](https://portswigger.net/burp/documentation/dast) ve [AI ürün ayrımı](https://portswigger.net/burp/documentation/ai-features) bu sınırları açıklıyor.

| Öğrenme işi | İlk seçenek | Kontrol edilecek koşul |
|---|---|---|
| Bir HTTP isteğini gözlemek ve Repeater ile karşılaştırmak | Community veya Professional | Scope, geçerli oturum ve hedef bağlantısı |
| Çalışmaya kapanıştan sonra aynı proje verisiyle dönmek | Professional disk projesi | Depolama, veri hassasiyeti ve sürüm uyumu |
| Kurumda düzenli scan ve rol yönetimi | DAST | Ayrı ortam, yetki ve scan politikası |
| Araç içinde AI yardımı | İlgili Pro/DAST özelliği | Etkinleştirme, veri paylaşımı ve maliyet |

Tablo bir satın alma listesi değildir. Önce öğrenme işini tanımla; örneğin iki yanıtı kontrollü karşılaştırmak için otomatik Scanner sonucu gerekmez. Ücretli özellik yoksa temel hipotezi manuel istek/yanıt ile çalış, otomasyon adımını “ortamda doğrulanmadı” olarak bırak.

## Proje ve ayar farklı şeylerdir

Temporary proje iki masaüstü edition'da bellekte tutulur ve kapanınca veri kaybolur; disk projesi Professional özelliğidir. Ayar dosyası saklamak, bütün HTTP geçmişini saklamak anlamına gelmez. [Project files](https://portswigger.net/burp/documentation/desktop/projects) bu farkı belirler. Bir öğrencinin “ayarlarım geri geldi ama isteklerim yok” gözlemi bu nedenle lisans hatası olmadan da açıklanabilir.

İlk çalışma kaydına şu alanları yaz: edition, gözlenen sürüm, temporary/disk seçimi, hedef kapsamı, hangi araçların kullanılacağı, kaydedilecek minimum veri. Bilinmeyen alanları “bilinmiyor” bırak. Bu kayıt daha sonra “düğme bende yok” teşhisinde sürüm farkı ile farklı proje/edition durumunu ayırır.

## Kontrollü karar alıştırması

Senaryomuzda öğrenci Community kullanıyor, kendisine ait yerel uygulamadan üç GET isteğini karşılaştırmak istiyor ve ücretli lisansı yok. Başarı ölçütü “hangi istek nesne sahibini değiştiriyor?” sorusuna kanıtla cevap vermek; bir Scanner raporunun varlığı değil. Tarayıcı→Proxy→Repeater rotasını seç, referans isteği ve tek değişkenli varyantı açıklamalı sakla. Disk projesi kullanamadığı için çalışma bittiğinde hangi mesajların güvenli temsilî örnek olarak notlaştırılacağını önceden belirle.

<details><summary>Üç alıştırma ve gerekçeli cevap</summary>

1. Pro belgesinde görülen bir düğme yoksa ilk üç kontrol? Edition, kurulu sürüm ve doğru araç/bağlam. Yeniden kurulum ilk kanıt değildir.
2. DAST sonucu alan kişi otomatik olarak Pro masaüstü özelliğine sahip midir? Hayır; ürün ve hesap yetkileri ayrı değerlendirilir.
3. Kendi ilk çalışma kaydını yaz: “Community; sürüm gözlenmedi; temporary; yalnız example.test yerel fikstürü; Proxy+Repeater; ham oturum verisi kalıcı nota taşınmayacak.” Bilinmeyeni sayı uydurmadan tutmak tekrar üretilebilirlik sağlar.

</details>

Mevcut genel kavram dizini: Burp Suite (bu derleme dışında)

## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Burp Suite documentation: desktop editions](https://portswigger.net/burp/documentation/desktop)
- [Burp Suite DAST](https://portswigger.net/burp/documentation/dast)
- [AI features](https://portswigger.net/burp/documentation/ai-features)
- [Project files](https://portswigger.net/burp/documentation/desktop/projects)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop)
- [portswigger.net](https://portswigger.net/burp/documentation/dast)
- [portswigger.net](https://portswigger.net/burp/documentation/ai-features)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/projects)
