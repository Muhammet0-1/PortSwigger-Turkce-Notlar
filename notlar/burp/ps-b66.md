---
id: ps-b66
title: Site map kaydının kaynağını ve istenmişlik durumunu izlemek
tur: ders
seviye: orta
on_kosullar:
- B03
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/target
- https://portswigger.net/burp/documentation/desktop/tools/target/site-map
- https://portswigger.net/burp/documentation/desktop/tools/target/unrequested-items
- https://portswigger.net/burp/documentation/desktop/tools/target/manual-app-map
- https://portswigger.net/burp/documentation/desktop/tools/target/site-map/getting-started
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community; açıkça belirtilen alt işlevler Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B03](ps-b03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Professional ve Community; açıkça belirtilen alt işlevler Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Site map kaydının kaynağını ve istenmişlik durumunu izlemek

## Hedef ve ön koşul

[B03 - Scope kurallarını izin sınırına çevirmek](ps-b03.md) ve [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md) sonrasında site map'te bulunan bir URL için bildiğimiz ve henüz bilmediğimiz şeyleri ayır. Scope eşlemesi önceki derste işlendi; burada haritayı oluşturan gözlemin kökenine odaklanıyoruz. Genel Target ve site map iki masaüstü edition'da bulunur. Scanner ve ona bağlı crawl/issue işlevleri Professional koşuluyla ele alınır. Bu notta tarayıcı açılmadı veya URL istenmedi.

## Harita birden fazla kanıt kaynağını birleştirir

Site map, Proxy'den istenen kaynakları, yanıtlardan çıkarılan olası içeriği, tarama/keşif sonuçlarını ve elle eklenen öğeleri bir araya getirir. URL görünümü hiyerarşiktir; method bilgisi aynı yolun farklı HTTP işlemlerini ayırır. [Site map](https://portswigger.net/burp/documentation/desktop/tools/target/site-map). Bu nedenle haritada bir kayıt bulunması tek tür gözlemi temsil etmez.

Özgün masa başı haritamızda üç satır olsun:

| Kayıt | Köken | Elimizdeki bilgi |
|---|---|---|
| GET /katalog | Önceden alınmış sentetik yanıt | Bu bağlamda mesaj çifti var |
| GET /taslak | HTML içindeki link | Başvuru var; hedef yanıtı yok |
| POST /onizleme | Elle eklenmiş şablon | Planlanan istek var; sonuç yok |

Bu üç satırı “üç endpoint doğrulandı” diye birleştirmek kökeni siler. Bir link eski veya bozuk olabilir; elle hazırlanan şablon uygulamada hiç desteklenmeyebilir. Harita, bu farkları soracak başlangıç noktasıdır; eksiksiz varlık envanteri veya yetki belgesi değildir.

## Gri öğe başarısız istek demek değildir

Belgede siyah yazı istenmiş, gri yazı henüz istenmemiş öğeyi gösterir. Passive crawling yanıtlardaki başvurulardan gri öğeler çıkarabilir; Time requested ile bu kayıtlar gruplanabilir. [İstenmemiş öğeler](https://portswigger.net/burp/documentation/desktop/tools/target/unrequested-items). Gri öğeyi 404 veya ağ hatası olarak yorumlamayız: henüz o gözlem yapılmamıştır.

Kendi örneğimizde `/taslak` linki yanıtın yardım bölümünde görünsün. Buradan yalnız “bu metin bu hedefe başvuruyor” çıkar. Yolun mevcut olduğu, bu kullanıcıya açık olduğu veya aynı anda aynı veriyi döndüreceği sonucu çıkmaz. Source sayfayı ve linkin bağlamını korumak, ileride yapılabilecek yetkili kontrolün neden seçildiğini açıklar. Burada sırf griyi siyaha çevirmek için istek göndermiyoruz.

## Birleştirilmiş harita ile izole tarama farklı kapsam taşır

Projedeki düzenli, izole olmayan taramaların verisi ortak Target haritasında birleşebilir. Isolated scan kendi görev görünümünde yalnız o taramanın haritasını sunar. [Haritaya erişim kapsamı](https://portswigger.net/burp/documentation/desktop/tools/target/site-map#accessing-the-site-map). Ortak görünümdeki her satırı son çalıştırılan taramaya atfetmek bu yüzden yanlıştır.

Sentetik örnekte Pazartesi yalnız anonim ekran, Salı A hesabı ekranı haritaya eklenmiş olsun. Ortak görünüm her ikisini taşıyabilir. “Salı A ile bu bütün URL'leri gördük” iddiası, her kayıt için köken ve zaman yoksa desteklenmez. İzole görünüm daha dar kaynak kümesi sağlar; yine de uygulamanın tüm işlevlerinin keşfedildiği anlamına gelmez. İzolasyon veri karışmasını sınırlar, kapsam eksikliğini otomatik gidermez.

## Manuel gezinme de aktif eylemlerden oluşur

Manuel mapping, tarayıcıyla izlenen akışları Proxy üzerinden haritaya taşır; otomatik crawler ise gezinme yollarını Scanner'ın yeniden kullanabileceği biçimde ele alır. [Manuel haritalama](https://portswigger.net/burp/documentation/desktop/tools/target/manual-app-map). Manuel sözcüğü pasif veya etkisiz anlamına gelmez: form gönderimi uygulama durumunu değiştirebilir.

Kendi eğitim planımız bir taslak oluşturma ekranını içeriyor olsun. Formu okumak, önizleme açmak ve kaydetmek üç farklı eylemdir. Haritanın dolması için bütün düğmelere basmayı koşulsuz hedef yapmayız; izin verilen akışlar ve durum etkileri önce yazılır. Başlangıç öğreticisindeki site map adımları da burada belge olarak okundu; lab açılmadı veya tamamlandı sayılmadı. [B24 - Stateful crawl ile URL listesinden gezinme grafiğine geçmek](ps-b24.md) yol ve durumun neden yalnız URL kümesine indirgenemediğini tamamlar.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Gri `/taslak` öğesi var. Yolun 404 döndüğü söylenebilir mi? Hayır; istenmemiş öğenin yanıtı bilinmiyor.
2. Ortak haritada A ve B rollerinden kayıtlar var. Son tarama A olduğuna göre hepsi A verisi midir? Hayır; köken/zaman veya izole tarama kaydı gerekir.
3. Üç örnek satıra “gözlem”, “çıkarım” ve “eksik kontrol” alanlarını ekle. Link için gözlem başvuru metni, çıkarım olası kaynak, eksik kontrol ise yetkili hedef yanıtıdır. Gözlemden fazlasını tamamlandı işaretleme.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Burp Target tool](https://portswigger.net/burp/documentation/desktop/tools/target)
- [Site map](https://portswigger.net/burp/documentation/desktop/tools/target/site-map)
- [Reviewing unrequested items](https://portswigger.net/burp/documentation/desktop/tools/target/unrequested-items)
- [Manual application mapping](https://portswigger.net/burp/documentation/desktop/tools/target/manual-app-map)
- [Getting started with the site map](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/getting-started)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/target)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/target/site-map)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/target/unrequested-items)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/target/manual-app-map)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/target/site-map/getting-started)
