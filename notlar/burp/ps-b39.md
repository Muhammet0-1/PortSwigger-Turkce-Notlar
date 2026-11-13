---
id: ps-b39
title: DOM Invader gözlemini değiştirilmiş tarayıcı ortamından ayırmak
tur: ders
seviye: orta
on_kosullar:
- PF05
- B04
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/dom-invader
- https://portswigger.net/burp/documentation/desktop/tools/dom-invader/enabling
- https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings
- https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/main
- https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/misc
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: Professional ve Community Edition
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF05](../temeller/ps-pf05.md), [B04](ps-b04.md)

**Seviye:** orta  
**Edition:** Professional ve Community Edition  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DOM Invader gözlemini değiştirilmiş tarayıcı ortamından ayırmak

## Hedef ve ön koşul

[PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) ve [B04 - Tarayıcı proxy ve TLS trafiğini izlemek](ps-b04.md) sonrasında tarayıcı içi bir gözlem aracının sonucu hangi koşullarda etkilediğini kaydet. DOM Invader Professional ve Community'nin dahili tarayıcısında hazır gelir; ayrı bir dış tarayıcı kurulumu bu belge kapsamının parçası değildir. Bu çalışmada extension etkinleştirilmedi ve hiçbir sayfa test edilmedi.

## Etkinleşme ve kalıcı ayar aynı şey değildir

DOM Invader varsayılan kapalıdır; etkinleştirme ve bazı ayar değişiklikleri reload gerektirir. Tarayıcı önceki ayarları hatırlayabilir. [Başlangıç](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/enabling). Bu yüzden “yeni tarayıcı penceresi açtım” ifadesi temiz bir inceleme profili garantisi değildir. Gözlem defterinde açık modlar ve son reload zamanı yer alır.

Özgün senaryoda sabah yapılan deneyde olay otomasyonu açık kalmış, öğleden sonra aynı tarayıcı başka bir eğitim ekranında kullanılmış olsun. Ekran kendi kendine değişiyor gibi görünebilir; sebep uygulamanın normal davranışı yerine etkin test ayarı olabilir. Önce kullanılan profili kontrol etmek, rastgele hata avından daha açıklayıcıdır. Burada bu davranışın canlı tekrarı yapılmadı.

## Instrumentation kapsamı görünürlük sınırıdır

Sources ve sinks için instrumentation seçilebilir; varsayılan görünüm bütün olası kaynak ve sink'lerin eksiksiz listesi olarak okunmamalıdır. Kaynak, özellikle `eval()` instrumentation'ının davranışı değiştirebileceğini belirtir. [Ana ayarlar](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/main#customizing-sources-and-sinks). Bir sink'i uyumluluk için kapatmak analizi kolaylaştırabilir ama o sink'e ilişkin gözlem kapsamını da daraltır.

Üç satırlı özgün kontrol çizelgesi kur: araç kapalı temel akış, yalnız gereken gözlem açık akış, sorunlu hook kapalı akış. Beklenen ekran ve olay sırası aynı mı? Bu taslak canlı test izni sağlamaz; yetkili bir yerel labda karşılaştırmayı nasıl anlamlandıracağımızı gösterir. Sonuç yalnız üçüncü durumda görünüyorsa rapor hangi hook'un kapalı olduğunu taşır.

## Otomatik olaylar kullanıcı davranışı varsayımı ekler

Auto-fire events yükleme sırasında click ve mouseover tetikleyebilir; tüm kaynaklara canary eklemek işlevi bozabilir. Stack trace filtresi aynı kod konumuna giden kayıtları gizleyebilir. Redirect önleme de gerçek gezinme akışını değiştirir. [Misc ayarları](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/misc). Bu seçenekler yalnız ekran düzeni değildir; bazıları uygulamaya verilen girdiyi değiştirir.

Bir formun click olayının sunucu durumunu değiştirdiği modelde otomatik tetikleme salt okuma sayılamaz. Redirect'i durdurulmuş bir sayfada bulunan sink, normal akışta aynı anda ulaşılabilir olmayabilir. Filtrelenmiş tek satır da tek olay gerçekleştiği anlamına gelmez. Her bir ayar farklı bir varsayım ekler; hepsini “DOM Invader açık” başlığı altında gizlemek deneyi yeniden kurmayı zorlaştırır.

## Başlık kaldırma sonucu ayrı koşula taşır

Permissions-Policy kaldırma seçeneği ürünün bazı özellikleriyle uyumluluk amacı taşıyabilir. Bunun kullanıldığı bir inceleme, sunucunun özgün başlıklarıyla gerçekleşen davranışın aynısı olarak sunulmaz. Benzer şekilde özel callback kodu eklemek de inceleme profilinin parçasıdır. Çıktıdaki canary görüldüğünde önce hangi ortamda görüldüğü sorulur; sonra uygulamadaki anlamı değerlendirilir.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Yeni pencere açıldı. Eski DOM Invader ayarı kesin kapalı mı? Hayır; ayarların hatırlanması etkin olabilir, gerçek profil kontrol edilir.
2. Sink listesinde kayıt yok. Bütün sink'ler güvenli mi? Hayır; instrumentation, yol ve olay kapsamı sınırlı olabilir.
3. “Araç kapalı / gerekli hook açık / problemli hook kapalı” çizelgesine olay ve redirect sütunu ekle. Aynı görünen sonucu farklı koşullarda aldığını kaydetmek, araç etkisini uygulama davranışından ayırmaya yardım eder.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [DOM Invader](https://portswigger.net/burp/documentation/desktop/tools/dom-invader)
- [Enabling DOM Invader](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/enabling)
- [DOM Invader settings](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings)
- [Main DOM Invader settings](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/main)
- [Miscellaneous DOM Invader settings](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/misc)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/dom-invader)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/enabling)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/main)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/dom-invader/settings/misc)
