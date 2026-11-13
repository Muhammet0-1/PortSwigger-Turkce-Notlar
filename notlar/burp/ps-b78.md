---
id: ps-b78
title: DAST başlangıç URLsi ile etkin tarama kapsamını ayırmak
tur: ders
seviye: orta
on_kosullar:
- B03
- B50
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/setting-site-scope
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve Self-hosted web app site scope; UI belge gözlemi
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B03](ps-b03.md), [B50](ps-b50.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve Self-hosted web app site scope; UI belge gözlemi  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST başlangıç URLsi ile etkin tarama kapsamını ayırmak

## Hedef ve ön koşul

[B03 - Scope kurallarını izin sınırına çevirmek](ps-b03.md) ve [B50 - DAST site ağacında ayar mirası ve etkin yapılandırma](ps-b50.md) sonrasında başlangıç URL'si, otomatik türetilen scope ve yetkilendirilmiş hedef sınırını üç ayrı alan olarak yaz. B03 masaüstü scope temelini, B50 site ayar mirasını anlatır. Bu ders DAST web app site kapsamının özel türetme davranışını inceler. Kaynak Cloud ve Self-hosted etiketlidir; dashboard'suz CI YAML davranışına aynı UI kuralları otomatik taşınmaz. Hiç site kaydedilmedi veya tarama başlatılmadı.

## Başlangıç adresi dar bir izin belgesi değildir

Basic mode başlangıç URL'lerinden kapsam üretir. Kök alan adı alt domain'leri kendiliğinden içermez; dizin kapsamı için son eğik çizgi önemlidir. Belgede `/catalog/` dizin kapsamı, `/catalog` ise alan adı düzeyinde kapsam oluşturur. [Scope türetme](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/setting-site-scope#using-basic-scope-control).

Özgün modelimizde yalnız `egitim.example.test/arsiv/` altındaki ders kartları için çalışma izni verilsin. Başlangıç kutusuna `/arsiv` yazmak, insana aynı yer gibi görünse bile bu ürün kuralında daha geniş scope oluşturabilir. Bir URL'nin yanıtının arşiv sayfası olması etkin kapsamın yalnız arşiv olduğunu kanıtlamaz. Giriş adresinin anlamı ile kapsam türetme algoritmasının anlamı ayrıdır.

Bu nedenle taslak çalışma defterinde üç sütun bulunur: izin metnindeki sınır, başlangıç URL'si, oluşan in/out scope. Son sütun ilk sütunu aşarsa tarama planı uygulanmaz. Araç bir siteyi kaydetmeye izin verse de hedef sahibinin verdiği yetki genişlemez. Buradaki `.test` adları sentetiktir; DNS veya HTTP erişimi yapılmadı.

## Geniş başlangıç dar başlangıcı sınırlamaz

Örtüşen başlangıçların türettiği kapsamda geniş olan belirleyicidir. Basic mode içinde ayrıca in-scope ve out-of-scope prefix'leri düzenlenebilir. [Örtüşme](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/setting-site-scope#what-happens-when-start-urls-overlap), [elle düzenleme](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/setting-site-scope#manually-editing-the-scope).

Kendi örneğimizde ilk kayıt yalnız `/arsiv/`, ikinci kayıt yanlışlıkla kök `/` olsun. İki başlangıç var diye kapsamların kesişimi alınmış olmaz. Öğrenci “dar URL de listede” diyerek kökün etkisini gözden kaçırabilir. İzinli hedef matrisi yalnız olumlu örneklerden oluşmamalıdır: arşiv kartı, aynı hostta arşiv dışı sayfa ve ayrı alt domain ayrı kontrol satırlarıdır.

Out-of-scope girdisi bir tasarım niyetini açık eder; onun gerçekten doğru sözleşmeyi ifade ettiği ayrıca incelenir. Bir query değeriyle yön değiştiren işlevi yalnız dizin prefix'iyle güvenli/izinsiz diye ayırmaya çalışmak yetersiz olabilir. Uygulama işlemi URL kümesinden daha ayrıntılıdır. Kapsam tablosu “bu yolu inceleme” kararını kaydeder; uygulamanın bütün yan etkilerini kanıtlamaz.

## Advanced modunda başlangıçları ayrıca kapsa

Advanced kurallar başlangıçtan otomatik üretilmez; başlangıçlar in-scope kurallarca kapsanmalıdır. Protokol, host/IP, port ve file koşulları birlikte eşleşir; boş bileşen serbest eşleşir. File query string'i dikkate almaz. [Advanced sözleşmesi](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/setting-site-scope#using-advanced-scope-control). Regex kullanabilmek daha dar bir kural yazıldığını kendiliğinden göstermez.

Özgün URL matrisinde `https://egitim.example.test/arsiv/kart?kip=oku` ve aynı yolun `kip=duzenle` değeri bulunsun. File bileşenine göre bu iki satır aynı yola sahiptir. Birinin okunabilir, diğerinin yan etkili olması farklı bir uygulama kuralıdır; query'yi görmeyen scope bileşeninden bu ayrımı beklemeyiz. Çalışma izinleri yalnız okuma akışını kapsıyorsa ayrıca bu iş akışını sınırlandıran, doğrulanmış bir plan gerekir.

Benzer şekilde host alanını boş bırakıp yalnız `/arsiv/` yolunu belirtmek, zihindeki tek host niyetini ifade etmez. Kuralın her bileşeni bağımsız yazılır ve tam URL örnekleriyle değerlendirilir. Bu ders regex motoru veya DAST matcher uygulamıyor; gerçek motorun davranışı denendi iddiasında bulunmuyor.

## Kayıt başarısı kapsam doğruluğu değildir

Kaynak başlangıçları kapsamayan advanced yapılandırmanın kaydedilemeyeceğini belirtir. Bu bir tutarlılık kontrolüdür; bütün izinsiz yolların dışarıda kaldığına ilişkin olumlu kanıt değildir. Kendi matrisimizde başlangıç URL'si doğru eşleşirken yanlış ikinci host da eşleşebilir. İlk satırı geçen kontrolün, diğer satırın hatasını bulması beklenmez.

Scope değiştirildikten sonra önceki taramanın kapsadığı alanla yenisini aynı kabul etmeyiz. Sonuç karşılaştırmasına kapsam sürümü ve gerekçesi eklenir. Daha az bulgu çıkması daralan URL kümesinden kaynaklanabilir; bunu doğrudan düzeltme başarısı diye yorumlamak hatalıdır. B55 sonuçların karşılaştırılabilirliğini tamamlar.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. İzin yalnız `/arsiv/`, başlangıç `/arsiv`. “Aynı sayfa açılıyor” gerekçesi yeterli mi? Hayır; Basic scope türetmesi daha geniş olabilir. Oluşan kapsam izin tablosuyla karşılaştırılmalıdır.
2. Hem kök hem `/arsiv/` başlangıcı var. Etkin scope dar olan mı? Belgedeki türetme geniş olanı korur; dar kaydın varlığı bir kısıtlama değildir.
3. Yalnız File ile `kip=oku` ve `kip=duzenle` ayrılır mı? Hayır, query bu bileşende yok sayılır. İki satırı aynı yol olarak yaz, farklı işlem yetkisini ayrı sınır olarak göster. Bu tablo ürün üzerinde test edilmedi.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Setting the site scope](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/setting-site-scope)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-web-apps/setting-site-scope)
