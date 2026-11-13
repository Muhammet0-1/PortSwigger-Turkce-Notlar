---
id: ps-b65
title: Intruder koşusunu düzenleme yeniden isteme ve kayıt ömrüyle izlemek
tur: ders
seviye: orta
on_kosullar:
- B64
- B37
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack
- https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/managing-tabs
- https://portswigger.net/burp/documentation/desktop/tools/intruder/results/editing-attacks
- https://portswigger.net/burp/documentation/desktop/tools/intruder/results/saving-attacks
- https://portswigger.net/burp/documentation/desktop/tools/intruder/results/workflow
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community; belirtilen kayıt ve liste özellikleri Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B64](ps-b64.md), [B37](ps-b37.md)

**Seviye:** orta  
**Edition:** Professional ve Community; belirtilen kayıt ve liste özellikleri Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Intruder koşusunu düzenleme yeniden isteme ve kayıt ömrüyle izlemek

## Hedef ve ön koşul

[B64 - Intruder capture ve view filtrelerinde gözlem kaybını yönetmek](ps-b64.md) ve [B37 - Organizer içinde snapshot kökenini ve çalışma durumunu korumak](ps-b37.md) sonrasında bir Intruder sekmesi, sonuç koşusu ve kaydedilmiş kanıtın aynı şey olmadığını açıkla. Professional kayıt seçenekleriyle Community'deki genel araç işleyişi ayrılır. Mevcut lisans, disk tabanlı proje veya gerçek Burp davranışı burada doğrulanmadı. Örnek durum çizelgeleri eğitim için tasarlanmıştır.

## Yapılandırmayı kopyalamak gözlemi kopyalamaz

Bir sekme yapılandırması kaydedilebilir/kopyalanabilir; Intruder'dan gönderilen şablon yeni bağımsız sekme açabilir. Sonuç penceresi koşunun yapılandırma kopyasını taşır. [Yapılandırma](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack) ve [sekme yönetimi](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/managing-tabs). Aynı ayarlar iki ayrı zamanda çalıştırılmışsa iki ayrı deney vardır.

Kendi örneğimizde K1 şablonu sabah, K2 kopyası öğleden sonra kullanılsın. Arada oturum, sunucu verisi veya havuz paylaşımı değişebilir. Yapılandırmaların aynı hash'e sahip olması ortamın aynı kaldığını kanıtlamaz. Bu nedenle koşu kimliği, zaman, kullanılan veri listesi ve oturum bağlamı şablondan ayrı kaydedilir. Bir sekmeye “sonuç iyi” adı vermek, hangi koşunun incelendiğini açıklamaz.

## Düzenleme bir geçiş sınırı oluşturur

Çalışan koşuda birçok ayar değişebilir; attack type, payload positions ve payload type temel yapıdır ve yeni koşu gerektirir. Belge düzenlemeden önce duraklatmayı önerir; ara tuş vuruşları bile etkili olabilir. [Koşu düzenleme](https://portswigger.net/burp/documentation/desktop/tools/intruder/results/editing-attacks).

Özgün örnekte sayı üst sınırı 120 iken bunu 180 yapmak için önce son iki rakam silinsin. Ara değer 1 olabilir. Değişikliğin tek atomik “120→180” olacağını varsaymak yanlıştır. Sonuçlar birdenbire tamamlanırsa hata sunucudan önce istemci ayar geçişinde aranmalıdır. Daha genel olarak koşunun yarısında kural değiştiğinde satırlar farklı deney tanımlarına ait olabilir. Duraklatmak bu farkı kayda geçirmek için bir sınır sağlar; eski satırların kendiliğinden yeni kuralla yeniden üretildiği anlamına gelmez.

## Request item again eski gözlemi güncelleyebilir

Bu işlem seçili öğeyi tekrar kuyruğa alır ve satırdaki mesajları yeni sonuçla günceller. [Yeniden isteme](https://portswigger.net/burp/documentation/desktop/tools/intruder/results/workflow#request-item-again). Dolayısıyla incelemeden önceki anomaliyi korumak istiyorsak onun bağımsız kanıt kaydına ihtiyaç vardır.

Kendi fixture'ımızda öğe7 ilk denemede timeout, tekrarında 200 olsun. Son tabloda yalnız 200 görünmesi ilk timeout'un hiç yaşanmadığını göstermez. “Tekrar edemedi” ile “ilk gözlem yanlış kaydedildi” farklı açıklamalardır. Aynı şekilde tekrar başarılı olduğunda ilk farkın ağdan mı uygulama durumundan mı kaynaklandığını tek başına bilemeyiz. Önce/sonra etiketleri ve temel ayar değişiklikleri nedensel yorumu korur.

## Kayıt türü neyin yeniden incelenebileceğini belirler

Professional, tabloyu, yanıtları, yapılandırmayı veya disk tabanlı projeye tam koşuyu kaydedebilir. Varsayılan olarak attack kalıcı kaydedilmez; pencereyi kapatmak devam eden işi arka planda bırakma seçeneği sunabilir. Eski state dosyaları okunabilir, yeni attack bu biçimde kaydedilemez. [Kaydetme ve kapatma](https://portswigger.net/burp/documentation/desktop/tools/intruder/results/saving-attacks).

Save item seçili öğeyi istek, yanıt ve metadata içeren XML kaydına çıkarabilir. Yalnız CSV benzeri tabloyu saklamak ham yanıtları korumaz; yalnız yapılandırmayı saklamak önceki sunucu cevabını yeniden yaratmaz. Yanıt saklamak ise tek başına kullanılan bütün koşulları açıklamayabilir. Özgün kayıt planımız koşu özeti, ilgili ham öğe, veri listesi ve yorum katmanını ayrı tutar. Gereksiz cookie veya tokenlar paylaşım kopyasına taşınmaz. [B38 - Organizer koleksiyonlarında kopya paylaşım ve dışa aktarım sınırları](ps-b38.md) Organizer arşivleri için aynı kanıt ömrü sorusunu tamamlar.

Sonuçtan tarayıcıya geçiş de yeni etkiler doğurabilir: Show response in browser seçili ana yanıtı sunarken alt kaynaklar ek istek üretebilir; Request in browser yeniden istek gönderir ve oturum seçimi önemlidir. Bu nedenle kaydı görüntüleme niyetiyle bir yürütme adımına geçilmez. Bu dersin bütün örnekleri ağsızdır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Yapılandırma dosyası önceki 500 yanıtını kanıtlar mı? Hayır; üretim ayarını saklar, tarihsel sunucu yanıtını değil.
2. Timeout satırına Request item again uygulandı, şimdi 200. İlk olay nerede? Satır güncellenmiş olabilir; korunmuş önceki kanıt yoksa tarihsel ayrıntı kaybedilmiş olabilir.
3. İki koşu için kayıt şeması yaz. Koşu ID, şablon/listelerin sürümü, zaman, oturum bağlamı, havuz/filtre ayarı, ham öğe referansı ve yorum ayrı alanlar olmalı. Böylece aynı yapılandırmayı farklı gözlemle karıştırmazsın.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Configuring Burp Intruder attacks](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack)
- [Managing Burp Intruder attack tabs](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/managing-tabs)
- [Editing attacks](https://portswigger.net/burp/documentation/desktop/tools/intruder/results/editing-attacks)
- [Saving attacks](https://portswigger.net/burp/documentation/desktop/tools/intruder/results/saving-attacks)
- [Burp Intruder workflow tools](https://portswigger.net/burp/documentation/desktop/tools/intruder/results/workflow)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/managing-tabs)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/results/editing-attacks)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/results/saving-attacks)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/results/workflow)
