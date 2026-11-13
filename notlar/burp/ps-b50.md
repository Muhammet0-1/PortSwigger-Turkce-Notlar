---
id: ps-b50
title: DAST site ağacında ayar mirası ve etkin yapılandırma
tur: ders
seviye: orta
on_kosullar:
- B49
- B26
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/managing-your-sites/manage-site-tree
- https://portswigger.net/burp/documentation/dast/user-guide/managing-your-sites/site-settings/scan-configurations/folder-configs
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B49](ps-b49.md), [B26](ps-b26.md)

**Seviye:** orta  
**Edition:** DAST Cloud ve dashboard içeren self-hosted; alt özellik koşulları metinde  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST site ağacında ayar mirası ve etkin yapılandırma

## Hedef ve ön koşul

[B49 - DAST kullanıcı grup rol ve site izinlerini birlikte modellemek](ps-b49.md) ve [B26 - Audit bütçesini hız doğruluk ve atlanan kapsamla okumak](ps-b26.md) sonrasında klasör yapısının yalnız görsel düzen olmadığını, ayar mirasının scan davranışını değiştirebildiğini açıkla. Cloud/self-hosted dashboard modeli ele alınıyor. Site taşınmadı, yapılandırma değiştirilmedi ve scan başlatılmadı.

## Klasör görünümü kapsamı birleştirir

Site tree klasörleri gruplama, toplu dashboard ve erişim kısıtları için kullanılır. Bir siteyi başka klasöre taşımak dolayısıyla yalnız ismini başka yerde göstermek değildir. [Site tree](https://portswigger.net/burp/documentation/dast/user-guide/managing-your-sites/manage-site-tree). Erişim ve yapılandırma sonuçları kendi kurallarıyla ayrıca değerlendirilir.

Özgün ağaçta “Eğitim” klasörünün altında “Hızlı” ve “Ayrıntılı” alt klasörleri olsun. Bir site Ayrıntılı'dan Hızlı'ya taşındığında sayı grafikleri ve potansiyel ayar mirası değişir. Sonraki taramanın daha kısa sürmesini uygulamanın sadeleşmesi diye yorumlamak hatalı olabilir. Değişen organizasyon yapısı da deney koşuludur.

## Alt yapılandırma yalnız değiştirdiğini ezer

DAST custom config'leri hiyerarşik sırayla birleştirir; çatışmada listedeki daha alttaki değişiklik önceliklidir. Varsayılan bırakılan ayarlar üsttekini override etmez. Kaynak bu davranışın Professional'dan farklı olduğunu özellikle belirtir. [Birleştirme](https://portswigger.net/burp/documentation/dast/user-guide/managing-your-sites/site-settings/scan-configurations/folder-configs#how-scan-configurations-are-combined).

Özgün ve ürün değerlerinden bağımsız model:

| Katman | Açık değişiklik | Dokunulmayan ayar |
|---|---|---|
| Üst klasör | İstek aralığı A | Diğerleri |
| Alt klasör | Crawl derinliği B | İstek aralığı |
| Site | Crawl derinliği C | İstek aralığı |

Etkin modelde istek aralığı üstten A, derinlik siteden C gelir. Site ekranında aralığa dokunmamak onu otomatik global default'a döndürmez. A/B/C burada yalnız semboldür; doğrulanmış UI alan adı/değer seti veya çalıştırılmış profil değildir. Amaç miras mantığını öğretmektir.

## Preset ile custom aynı seçim modeli değildir

Birden çok seviyede preset seçilmişse en alt preset kullanılır, üst preset'ler göz ardı edilir. Custom ile karışımda birleştirme kuralları önemlidir; istek throttling gibi ayarlar custom gerektirir. [Preset birleşimi](https://portswigger.net/burp/documentation/dast/user-guide/managing-your-sites/site-settings/scan-configurations/folder-configs#how-preset-scan-modes-are-combined). Bütün seviyelerin adını rapora yazmak, etkin ayarların hepsinin toplandığı anlamına gelmez.

Özgün karşıörnekte üstte ayrıntılı preset, altta hızlı preset var. Üstteki adı görüp scan'i ayrıntılı saymak yanlış kapsam iddiası üretir. Kontrol, site Details içindeki etkin sıralamayı ve gerçekten değiştirilen ayarları okumaktır. Sadece profil adını değiştirmenin güvenlik kontrolü kapsamını doğruladığı düşünülmez.

## Taşıma sonrası karşılaştırmanın koşullarını yenile

İki scan'i kıyaslamak için uygulama sürümü, login bağlamı, scope ve config mirası aynı tabloda bulunur. Bulguların azalması düzeltmeden, daha dar scope'tan veya değişmiş audit bütçesinden kaynaklanabilir. Site ağacının önce/sonra konumunu kaydetmek bu alternatif açıklamalardan birini korur. Otomatik trendler aynı semantik kapsam varsayımını kendiliğinden ispatlamaz.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Site aralık ayarı varsayılan bırakıldı, üstte A değişikliği var. A sıfırlanır mı? DAST kuralına göre dokunulmayan ayar üst değişikliği ezmez.
2. Üstte ve altta iki preset var. İkisi birleşir mi? Kaynağa göre en alt preset seçilir; custom karışımı ayrı değerlendirilir.
3. Site taşınmadan önce/sonra etkin ayar tablosu çiz. Sayısal trendi yorumlamadan scope, auth ve yapılandırma farkını görünür kıl.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Managing the site tree](https://portswigger.net/burp/documentation/dast/user-guide/managing-your-sites/manage-site-tree)
- [Defining the scan configuration for a folder](https://portswigger.net/burp/documentation/dast/user-guide/managing-your-sites/site-settings/scan-configurations/folder-configs)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/managing-your-sites/manage-site-tree)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/managing-your-sites/site-settings/scan-configurations/folder-configs)
