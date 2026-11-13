---
id: ps-b31
title: Collaborator polling kayıt ve negatif sonuç kontrolleri
tur: ders
seviye: orta
on_kosullar:
- B30
- B09
- PF02
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/collaborator
- https://portswigger.net/burp/documentation/desktop/settings/project/collaborator
- https://portswigger.net/burp/documentation/desktop/tools/collaborator/getting-started
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Professional; otomatik Scanner entegrasyonu ayrıca DAST
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B30](ps-b30.md), [B09](ps-b09.md), [PF02](../temeller/ps-pf02.md)

**Seviye:** orta  
**Edition:** Professional; otomatik Scanner entegrasyonu ayrıca DAST  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Collaborator polling kayıt ve negatif sonuç kontrolleri

## Hedef ve ön koşul

[B30 - Collaborator etkileşimini güvenlik etkisinden ayırmak](ps-b30.md) ve [B09 - Logger ile araç trafiği ve kayıt sınırını doğrulamak](ps-b09.md) sonrasında etkileşim görünmemesinin hangi katmanda araştırılacağını, sonuçların hangi sekmede tutulduğunu ve dışa aktarımdaki gösterimi açıkla. Masaüstü Collaborator Professional'dadır. Bu ders bütün adımları belge ve kâğıt üzerindeki kontrol tablosu düzeyinde tutar.

## Doğru sonuç bağlamını seç

Collaborator otomatik olarak 60 saniyede bir poll eder; elle Poll now seçeneği de vardır. Ayrı sonuç sekmeleri yalnız kendilerinde üretilen işaretlerin sonuçlarını gösterir. Intruder ile eklenen Collaborator girdilerinin sonuçları ise attack results içindedir. [Viewing results](https://portswigger.net/burp/documentation/desktop/tools/collaborator#viewing-results).

Dolayısıyla boş Collaborator tablosu bütün araçların sonuçlarının boş olduğunu kanıtlamaz. Özgün senaryoda X işareti birinci sekmede, Y ikinci sekmede üretilmiştir. Birinci sekmede Y aramak yanlış görünüm kontrolüdür. Başka bir senaryoda Intruder sonucu aranıyordur; aynı yanlış sonuç doğar. Bu ayrım test tekrarına karar vermeden önce incelenmelidir.

## Negatif sonucun dört farklı nedeni

| Katman | Sentetik olasılık | İncelenecek kayıt |
|---|---|---|
| Girdi | İşaret yanlış alana kondu | Gerçekte gönderilen request |
| Uygulama | İşlem gecikmeli veya alan kullanılmıyor | Beklenen akış ve zaman |
| Ağ | Hedeften dış çıkış yok | Yetkili ağ bağlamı |
| Gözlem | Yanlış sekme veya polling sorunu | Araç bağlamı ve ayarlar |

Bu tablo sonuç yokluğunu zafiyet yokluğuna çevirmeyi engeller. Liste her olasılığı tüketmez; örneğin izinli negatif kontrolün beklenen sessizliği de aynı görünümü üretir. Kontrolün amacı daha çok trafik göndermek değil, mevcut gözlemin neyi dışlayabildiğini belirlemektir.

Health check farklı servislerle etkileşimi ve polling'i sınar. [Collaborator settings](https://portswigger.net/burp/documentation/desktop/settings/project/collaborator). Ancak test makinesinden başarılı sağlık kontrolü hedef uygulamanın çıkış yolunu kanıtlamaz. Ayrıca health check ağ trafiğidir; burada çalıştırılmadı.

## İşaret yaşam döngüsü ve zaman

Özgün eğitim çizelgesinde X yalnız bir taslak isteğe, Y yalnız negatif kontrole ayrılır; gerçek Collaborator adresi kullanılmaz. X kaydı geç gelirse ilk isteğin kimliği korunur. Aynı işareti pek çok yerde tekrar kullanmak neden-sonuç atfını zorlaştırır. Polling zamanı, etkileşimin gerçekleştiği zamanla aynı şey değildir; raporda bu ikisi karıştırılmamalıdır.

Resmî başlangıç öğreticisi izinli Academy labında girdi gönderme ve polling adımlarını gösterir. [Getting started](https://portswigger.net/burp/documentation/desktop/tools/collaborator/getting-started). Burada yalnız metni okundu; lab açılmadı ve öğreticinin başarı sonucu kullanıcıya veya bu çalışmaya ait kabul edilmedi.

## Dışa aktarılan gösterimi doğru oku

CSV dışa aktarımında DNS ve HTTP mesajları Base64 gösterimindedir; tek SMTP etkileşimi `.eml` olarak çıkarılabilir. [Exporting results](https://portswigger.net/burp/documentation/desktop/tools/collaborator#exporting-results). Base64 bir şifreleme veya anonimleştirme katmanı değildir. İlgisiz uygulama verisi taşınıyorsa not kasasına bütünüyle kopyalamak yerine gerekli minimum alan ve redaksiyon uygulanır.

Ham ve yorumlanmış alanları ayırmak önemlidir: encoded mesaj metni, decoded örnek ve bundan çıkarılan gözlem ayrı kaydedilir. Dönüştürülmüş metin “sunucudan aynen geldi” diye sunulmaz. Gerçek olay kimliği varsa onu koruyan yerel kanıt kopyasıyla eğitim notundaki sentetik örnek birbirinden ayrılır.

<details><summary>Üç alıştırma ve çözümleri</summary>

1. 20 saniyede otomatik sonuç yok. Kesin başarısız mı? Hayır; poll aralığı, olay zamanı ve görünüm farklıdır.
2. Health check geçti. Hedefin dış erişimi kanıtlandı mı? Hayır; farklı ağ yoludur.
3. X ve Y için üretildiği sekme, istek etiketi, olay zamanı, polling zamanı ve sonuç kaydı tablosu tasarla. Bu alanlar gecikmeli ve yanlış sekme kaynaklı atıf hatalarını görünür kılar.

</details>


## Kaynak ve doğrulama kaydı

30 Ekim 2026 tarihinde kamu belge gövdeleri okunarak özgün eğitim sentezi yazıldı. Burp açılmadı; tarama, login, health check veya OAST etkileşimi çalıştırılmadı. Örnekler tasarım ve açıklama amaçlıdır. Yerel ürün sürümü, lisans ve kullanıcı öğrenme durumu bilinmiyor.

- [Burp Collaborator](https://portswigger.net/burp/documentation/desktop/tools/collaborator)
- [Collaborator settings](https://portswigger.net/burp/documentation/desktop/settings/project/collaborator)
- [Getting started with Burp Collaborator](https://portswigger.net/burp/documentation/desktop/tools/collaborator/getting-started)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/collaborator)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/project/collaborator)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/collaborator/getting-started)
