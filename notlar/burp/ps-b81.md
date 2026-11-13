---
id: ps-b81
title: DAST captured traffic girdisinde byte kayıt ve işlem sırasını ayırmak
tur: ders
seviye: orta
on_kosullar:
- B80
- B08
- PF11
kaynaklar:
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/adding-single-api
- https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/configure-endpoints
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı
edition: DAST Cloud/Self-hosted; Burp XML girdisi DAST 2026.10.2+ belge koşullu
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B80](ps-b80.md), [B08](ps-b08.md), [PF11](../temeller/ps-pf11.md)

**Seviye:** orta  
**Edition:** DAST Cloud/Self-hosted; Burp XML girdisi DAST 2026.10.2+ belge koşullu  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# DAST captured traffic girdisinde byte kayıt ve işlem sırasını ayırmak

## Hedef ve ön koşul

[B80 - DAST API tanımında dosya URL ve sürüm kapsamını izlemek](ps-b80.md), [B08 - Message editor ve Inspector ile temsil bayt ayrımı](ps-b08.md) ve [PF11 - Eşzamanlılık Atomiklik ve İşlem Durumunu Modellemek](../temeller/ps-pf11.md) sonrasında kayıtlı trafiğin API site girdisi olmasını bütün kullanıcı iş akışının yeniden oynatılması sanmadan açıkla. DAST Cloud/Self-hosted belgeleri kullanıldı; Burp XML desteği için belgede 2026.10.2 veya sonrası koşulu var. Kaynak export ve import davranışını açıklıyoruz; kullanıcı trafiği veya gerçek credential alınmadı.

## Kaydedilmiş istek tanımın yerine geçebilir

Burp XML veya HAR girdisindeki ayrık istekler endpoint olarak kullanılabilir. XML'de yinelenen kayıtlar birleştirilir, kullanılabilir URL/isteği olmayan kayıtlar atlanıp parse raporunda belirtilir. [Captured traffic](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/adding-single-api#adding-captured-traffic-as-an-api-definition). Dosya satırı sayısıyla endpoint sayısının aynı olması beklenmemelidir.

Özgün üç kayıtlık modelde bir normal listeleme iki kez, bir kart okuma bir kez yakalansın. Üç kaydın iki ayrı isteği temsil etmesi veri kaybını tek başına kanıtlamaz; birleştirme olabilir. Ancak hata nedeniyle atlanan kayıt başka bir durumdur. Birleştirilen tekrar ve ayrıştırılamayan öğe ayrı rapor kategorileri olarak okunmalıdır. Görünmeyen satırın nedenini bilmeden “bu işlev zaten kapsamda” sonucu çıkarılmaz.

Eğitim kaydı export edilen seçimin hangi gezinme dönemine ait olduğunu da tutar. İki hesabın trafiği tek dosyaya karıştıysa dosya adı güvenilir rol etiketi olmaz. Bu notta bunun gerçek örneği yaratılmadı; yalnız aktör bağlamının kayıtta neden korunması gerektiği modelleniyor.

## Base64 veri bütünlüğü sağlar gizlilik sağlamaz

Burp XML export'unda Base64 seçimi özgün request verisini korumaya yardımcı olur; seçilmezse body farklılaşabilir ve parse raporu uyarabilir. [XML ayrıntısı](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/adding-single-api#burp-xml-files). Bu, alanın gizlendiği veya credential'ın güvenle paylaşılabileceği anlamına gelmez.

Özgün örnekte Türkçe bir kart başlığı ve binary bir ek düşün. Ekranda benzer görünen içerik byte olarak değişmişse imza, uzunluk veya parser davranışı etkilenebilir. Hangi temsilin export edildiği ve import edildiği ayrı kontrol edilmelidir. “Base64 var” tek başına bütün pipeline'ın kayıpsızlığını kanıtlamaz; kontrollü başlangıç/sonuç eşitliği gerekir. Burada gerçek XML üretimi veya parser testi yapılmadı.

## Kayıtlı kimlik ile etkin kimlik farklılaşabilir

XML istekleri kayıtlı credential'larla gönderilir; site auth aynı adlı header'ı değiştirebilir. XML header'larından auth şeması otomatik çıkarılmaz. [Kimlik davranışı](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/adding-single-api#burp-xml-files). Bu nedenle bir kayıt dosyasının eski oturum taşıması, UI'da eksik auth işaretiyle aynı bilgi değildir.

Kendi senaryomuzda dosya rol A ile kaydedilmiş, site rol B için ayarlanmış olsun. Etkin isteğin hangi bileşeninin hangi kaynaktan geldiği açıklanmadan “A yetkisiyle test edildi” denemez. Ayrıca tokenın geçerli olması nesne yetkisinin doğru olduğu anlamına gelmez. Girdi hazırlanırken gerçek sırlar eğitim kasasına taşınmamalı; bu notun tüm rol adları sentetiktir.

## Bir dosya uygulama durum makinesi değildir

HAR için WebSocket girdileri, kaydedilen sıra ile replay ve scan öncesi kayıtlı değer düzenleme desteklenmez. Statik asset istekleri başlangıçta seçili değildir. [HAR sınırları](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/adding-single-api#har-files).

Özgün kütüphane akışında önce taslak oluştur, sonra yeni taslak kimliğini oku, ardından onayla adımları bulunsun. Bu üç isteğin arşivde bulunması sonraki koşuda aynı sırada ve yeni oluşturulmuş nesneyle yürütüleceğini garanti etmez. Eski nesne kimliği çalışıyorsa bile bu yeni akışın kurulduğu kanıtı değildir. Dosyanın işlem ön koşullarını koruduğu varsayımı açık kontrol ister.

İşlevin başarısızlığı veri şeması hatası, oturum eskimesi veya eksik önceki adım olabilir. Hepsini “endpoint güvenli” sonucuna indirgemek yanlış negatif yorum üretir. Asıl soru, hedeflenen davranışın gerekli başlangıç durumunda gerçekten sınanıp sınanmadığıdır.

## Filtre ve toplu seçim farklı eylemlerdir

Endpoint araması görünümü daraltır; üst checkbox filtrelenmiş satırların seçimini değiştirir. XML güncellemesinde iki sürümde ortak kalan isteklerin seçimleri korunur. [Endpoint seçimi](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/configure-endpoints#filtering-endpoints). Yeni sürümün bütün satırlarını eski seçimin devamı saymayız.

Kendi tablomuza üç GET ve iki değişiklik işlemi ekleyelim. GET filtresinde “tümünü seç” yalnız o görünür alt kümeye uygulanır; görünmeyenlerin mevcut seçimi ayrı incelenir. Filtreyi kaldırarak bütün seçimin gözden geçirilmesi, eksik kapsam niyetini bulur. Bu açıklama DAST içinde denenmiş UI kaydı değildir.

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. Üç XML kaydı iki endpoint oldu. Kesin bir istek kayboldu mu? Önce duplicate birleştirme ile parse nedeniyle atlamayı ayır; yalnız sayı yeterli değildir.
2. HAR'da oluştur→oku→onayla var. Otomatik sıralı iş akışı garantisi mi? Hayır; belgede kayıt sırasıyla replay desteği yok. Durum ön koşulları ayrıca kurulmalıdır.
3. GET filtresindeyken bütün kutuları seçtin. Değişiklik işlemleri kesin kapsam dışı mı? Hayır; görünmeyenlerin önceki seçimi bilinmiyor. Tam tabloyla etkili seçimi denetle.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde belirtilen kamu belge gövdeleri okundu. Bu özgün senaryolar açıklama amaçlıdır; Burp arayüzü açılmadı, canlı trafik veya lab işlemi yürütülmedi. Kurulu sürüm ve kullanıcının lisansı bilinmiyor.

- [Adding a single API](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/adding-single-api)
- [Viewing and configuring API endpoints](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/configure-endpoints)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/adding-apis/adding-single-api)
- [portswigger.net](https://portswigger.net/burp/documentation/dast/user-guide/scanning-apis/configure-endpoints)
