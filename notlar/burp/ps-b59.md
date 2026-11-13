---
id: ps-b59
title: Payload üreticilerinde veri biçimini ve sonlu alanı korumak
tur: ders
seviye: orta
on_kosullar:
- B58
- PF02
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-types
- https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-lists
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community; belirtilen kayıt ve liste özellikleri Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B58](ps-b58.md), [PF02](../temeller/ps-pf02.md)

**Seviye:** orta  
**Edition:** Professional ve Community; belirtilen kayıt ve liste özellikleri Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Payload üreticilerinde veri biçimini ve sonlu alanı korumak

## Hedef ve ön koşul

[B58 - Intruder attack type seçimini kombinasyon hesabıyla açıklamak](ps-b58.md) ve [PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md) sonrasında bir üreticiyi yalnız adına göre değil, üretmek istediğin değer kümesinin biçimine göre seç. Bu ders liste, sayısal üretim, boş değer ve yer tutucuların farklı varsayımlarını inceler. Hazır payload listeleri Professional özelliğidir; kaynaktaki genel edition başlığı her alt özelliğin iki üründe aynı olduğunu söylemez. Gerçek hesap, token veya saldırı listesi kullanılmaz.

## Liste bir veri sözleşmesidir

Simple list elle eklenen veya yüklenen öğeleri kullanır; Runtime file satır başına bir payload okur ve dosyanın tamamını belleğe yüklemeyi gerektirmez. Satır sonu payload'ın parçası değildir. [Liste biçimi](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-types#runtime-file). Bu iki seçimin mantıksal anlamı aynı olabilir; kaynak verinin biçimi aynı kalmalıdır.

Özgün fixture'ımız `kutu-01`, `kutu-02`, `kutu-02` olsun. Üç satır bulunması üç farklı kimlik bulunduğu anlamına gelmez. Tekrarı kaldırmak veri temizliği olabilir; fakat tekrar denemeleri arasındaki oynaklığı ölçmek amaçlanıyorsa deneyin yapısını değiştirir. Listeyi tasarlarken “benzersiz kimlik kümesi” ile “sıralı denemeler dizisi” arasında karar verilir. Aynı dosyanın ortasında sonradan düzenlenmesi de yeniden üretilebilirliği bozar; çalışma kopyası ve hash saklamak yararlıdır.

## Sayı gibi görünen kimlik metin olabilir

Numbers üreticisi sıralı/rastgele değerler ve biçim seçenekleri sunar; kayan nokta hassasiyeti ve basamak kırpma sınırları vardır. Random seçim tekrar edebilir. [Sayısal sınırlamalar](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-types#numbers). Dolayısıyla sabit genişlikli kimlik üretiminde yalnız ekranda sayı görünmesi yeterli değildir.

Kendi katalog modelimiz `K-0007` ile `K-7` değerlerini farklı anahtar sayar. Mantıksal sayı 7 aynı olsa da ön ek ve sıfır dolgusu anahtarın parçasıdır. `9999999999999999` gibi uzun bir diziyi metin olarak saklamak ile sayı üreticisinin iç temsilinden geçirmek aynı korumayı sağlamaz. Öğrenci önce sınır değerlerin son metnini karşılaştırır: ilk öğe, son öğe, genişlik geçişi ve ön ek. Beklenen kimlikleri koruyan küçük bir liste burada sayı üretmekten daha açıklanabilir olabilir.

## Boş payload ile değişmeyen istek ayrılır

Null payload boş değer üretir. Konum yoksa temel istek tekrar edebilir; dolu işaretli alan varsa boş değer o alanı siler. [Boş değer](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-types#null-payloads). Bu ayrım, tekrar ölçümü ile eksik alan denemesini birbirinden ayırır.

Sentetik `renk=§mavi§` örneğinde boş payload `renk=` üretir. İşaretlenmemiş `renk=mavi` isteğiyle aynı değildir. “Sunucu bazen farklı cevap veriyor” hipotezini sınamak isteyen kişinin yanlışlıkla alanı boşaltması, durum oynaklığı yerine giriş doğrulamasını ölçmesine neden olur. Bütçeli bir deneyde kaç tekrar yapılacağı önceden belirlenir; sınırsız üretim burada örneklenmez veya çalıştırılmaz.

## Hazır listeyi bağlama uyarlamak ayrı işlemdir

Professional hazır listelerinde `{base}` ve `{domain}` gibi yer tutucular bulunabilir; uygun işleme kuralıyla bağlama uyarlanırlar. [Yer tutucular](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-lists#placeholders). Listeyi yüklemek, bütün değerlerin uygulama için anlamlı olduğu anlamına gelmez.

Özgün güvenli örneğimiz `{renk}-kart` şablonu ve sabit `mavi` bağlamıdır. İstenen çıktı `mavi-kart` olur. Bu bizim tasarladığımız yer tutucu adıdır; Burp'un otomatik tanıdığı bir özellik diye sunulmaz. Gerçek dönüşüm kuralını açıkça yazmadan bir metin parçasının kendiliğinden yer değiştireceğini varsaymayız. Girdi kümesinin şekli, üretim üst sınırı ve dönüşüm sırası birlikte kaydedilir. Diğer payload türlerinin bütün ayrıntıları bu dersin kapsamına alınmadı; kaynak envanterindeki eşlenmemiş başlıklar açık kalır.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Beş rastgele değer üretmek beş benzersiz değer sağlar mı? Hayır; tekrar olabilir. Benzersizlik ayrı bir koşuldur.
2. Null payload ile üç değişmeyen istek tasarlamak için dolu bir konumu işaretlemek doğru mu? Hayır; işaretli metin boşla değişir. Konum yokluğu ile alanın boşaltılması ayrılmalı.
3. `K-0009`, `K-0010`, `K-0011` için bir fixture ve kontrol listesi yaz. Üç tam metni satırlara koy; `K-` ön ekini, dört rakamı ve sınır geçişindeki sıfırları denetle. Sayısal eşitlik yeterli kontrol değildir.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Burp Intruder payload types](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-types)
- [Predefined payload lists](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-lists)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-types)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/payload-lists)
