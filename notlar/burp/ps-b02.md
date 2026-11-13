---
id: ps-b02
title: Proje ömrü paylaşım ve güvenli yeniden açma
tur: ders
seviye: orta
on_kosullar:
- B01
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/projects
- https://portswigger.net/burp/documentation/desktop/projects/create-project-file
- https://portswigger.net/burp/documentation/desktop/projects/manage-project-files
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: 'Temporary: Community/Pro; disk proje işlemleri: Professional'
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B01](ps-b01.md)

**Seviye:** orta  
**Edition:** Temporary: Community/Pro; disk proje işlemleri: Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Proje ömrü paylaşım ve güvenli yeniden açma

## Hedef ve ön koşul

Edition seçimini bildikten sonra bir çalışmayı kaybetmeden, başka kullanıcının trafiğini veya etkin görevini yanlışlıkla devralmadan sürdürebilmeyi öğren. Önceki ders: [B01 - Ürün edition ve çalışma bağlamını seçmek](ps-b01.md). Bu dersteki dosya işlemleri açıklama amaçlıdır; gerçek proje açılmadı veya paylaşılmadı.

## Bir proje dosyasında ne taşınır

Disk projesi yalnız mesaj arşivi değildir; yapılandırma ve görev durumu da çalışmanın bağlamıdır. Artımlı kayıt “her değişiklik için Save” düşüncesini değiştirir; buna rağmen disk arızası, sürüm uyumsuzluğu ve veri paylaşımı kararları ortadan kalkmaz. Bir dosyayı güvenilir kabul etmek ile o dosyadaki hedeflerin bugün test iznine sahip olmak ayrı kararlardır.

Yeni disk projesinde yerel disk kullanılması önerilir. Başlatırken configuration dosyası yükleme, proje düzeyi ayarlarını alır; user düzeyi ayarlar bu adımda alınmaz. Bu ayrıntı, başka makinedeki aynı dosyanın neden farklı görünüm veya kullanıcı varsayımlarıyla açılabileceğini açıklar. [Proje oluşturma](https://portswigger.net/burp/documentation/desktop/projects/create-project-file).

## Yeniden açma karar ağacı

“Dosya tanıdık” demeden önce kaynak, tarih ve çalışmanın amacı belirlenir. Açılıştaki **Pause Automated Tasks** otomatik görevleri durdurma; **Trust this project file** ise potansiyel tehlikeli ayarları kabul etme kararıdır. Güven seçimini kaldırmak otomatik görevleri de durdurur, fakat bilinmeyen proje üzerinden proxy kullanmanın güvenli olduğunu kanıtlamaz. [Proje güven seçenekleri](https://portswigger.net/burp/documentation/desktop/projects).

Öğretim senaryosu: geçen ayki lab dosyası artık başka kişiye tahsisli bir hostname içeriyor. Dosyanın sana ait olması güncel hedef yetkisini yenilemez. Önce görevi duraklatılmış açma fikrini değerlendir, eski scope'u gözden geçir ve bu dosyayı yalnız kanıt okuma amacıyla kullan. Gerçek test için yeni yetkili lab bağlamı gerekir.

## Kopyalama paylaşma ve Collaborator

**Save copy** ile araç verisi ve kapsam seçilebilir. Collaborator kimliğini kopyaya katmak devam eden etkileşimleri görme yeteneğini de paylaşabilir. Aynı kimliği iki Burp örneğinde kullanmak raporlamayı karıştırabilir. Az sayıdaki mesajın paylaşım ihtiyacı bütün proje paylaşımından daha dar tasarlanmalıdır. Bozulmuş proje kurtarma çıktısı da normal çalışmayı sürdürmek için otomatik tercih değildir; kaynak kurtarma dosyasını salt okunur ele almayı önerir. [Proje yönetimi](https://portswigger.net/burp/documentation/desktop/projects/manage-project-files).

## Pozitif ve negatif kontroller

Bir paylaşım planının pozitif kontrolü, alıcının yalnız öğretilecek isteği ve gereken bağlamı anlayabilmesidir. Negatif kontrolü, ilgisiz kullanıcı trafiği, cookie veya devam eden OAST kimliğinin taşınmamasıdır. “Dosya açıldı” yalnız biçimsel başarıdır. Öğretilecek hipotez için hesap rolü, istek sırası ve beklenen güvenlik özelliği de korunmalıdır.

Tanı tablosu: geçmiş yoksa temporary/disk seçimini; ayar beklenenden farklıysa project/user ayrımını; beklenmeyen trafik varsa görev ve extension durumunu; sürüm sonrasında açılmıyorsa proje uyumluluğu ve kurtarma yolunu araştır. Orijinal dosyayı deneme alanına dönüştürme.

<details><summary>Alıştırmalar ve çözüm</summary>

1. “Temporary projeyi kapatınca ayar JSON'umdan geçmişi getiririm” neden yanlış? Ayar yapılandırmadır; geçmiş bellekte kalmış olabilir.
2. İki mesaja dayanan bulgu için hangi veri seçilir? Referans ve varyant, ilgili yanıtlar, zaman/rol bağlamı; ilgisiz proje trafiği çıkarılır.
3. Tekrar açma kontrolünü dört cümleyle tasarla. Kaynağı tanımla, otomatik görevi durdur, scope'un güncelliğini doğrula, yalnız gereken veriyi kullan. Bu sıra dosya güveniyle hedef yetkisini birbirine bağlamaz.

</details>


## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Project files](https://portswigger.net/burp/documentation/desktop/projects)
- [Creating project files](https://portswigger.net/burp/documentation/desktop/projects/create-project-file)
- [Managing project files](https://portswigger.net/burp/documentation/desktop/projects/manage-project-files)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/projects)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/projects/create-project-file)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/projects/manage-project-files)
