---
id: ps-b05
title: Proxy interception history ve görünmeyen mesaj
tur: ders
seviye: orta
on_kosullar:
- B04
- PF03
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/proxy/intercept-messages
- https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history
- https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history/filter-settings
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Community / Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B04](ps-b04.md), [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Community / Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Proxy interception history ve görünmeyen mesaj

## Hedef

Akıştaki mesajı durdurmak ile geçmişteki mesajı incelemek farklı işlerdir. [B04 - Tarayıcı proxy ve TLS trafiğini izlemek](ps-b04.md) sonrasında bir isteğin “gönderilmedi”, “kaydedilmedi”, “filtrelendi” veya “düzenlendi” durumlarını ayırabileceksin.

## Intercept bir bekleme noktasıdır

Intercept on seçili mesajları bekletir; Forward bırakır, Drop seçili isteğin hedefe ulaşmasını engeller. Intercept off mesajların otomatik iletilmesini sağlar. Çoklu seçimde hangi mesajları bıraktığına dikkat et: uygulama tek buton tıklamasında birden fazla istek oluşturabilir. Mesajın hedefini ve değiştirilen alanı kayıt altına almak, tarayıcının ekranda gösterdiği eylemden daha kesin bağlam sağlar. [Proxy intercept](https://portswigger.net/burp/documentation/desktop/tools/proxy/intercept-messages).

## History ile değişiklik izi

HTTP history, Proxy'den geçen trafiği Intercept kapalıyken de listeler. Düzenlenen mesajlar seçildiğinde değiştirilmiş sürüm ayrı görülebilir. Kaynak yalnız kullanıcının elle değişikliğini değil match-and-replace gibi otomatik değişimleri de ayırmayı gerektirir. [HTTP history](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history).

Öğretim senaryosu: browser `GET /training/item?id=7` üretir; Proxy'de id=8 yapılır. Ekrandaki formun hâlâ “7” göstermesi sunucuya 7 gittiğini kanıtlamaz. İnceleme kaydı “tarayıcı girdisi 7, gönderilen mesaj 8, hedef yanıtı şu nesne” şeklinde üç parçalı olmalıdır. Yanıtın 200 olması nesnenin sahibini ve erişimin yetkili olduğunu tek başına söylemez.

## Filtre deneyinin tasarımı

History display filter öğeleri silmez. Örneğin yalnız 2xx gösteren görünümde başarısız oturum istekleri görünmez; bu “bütün istekler başarılı” sonucunu üretmemeli. Listener filtresi iki test profili veya erişim kontrolü akışını ayırmaya yardım edebilir; ancak hesap bağlamını Cookie veya sunucu iş etkisiyle ayrıca doğrula. [History filtreleri](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history/filter-settings).

Kurgusal dört kaydı düşün: A=GET/200, B=POST/302, C=GET/403, D=GET/200. 2xx filtresinde A,D; filtre kapatılınca A,B,C,D beklenir. Bu sayım sentetik mantık örneğidir, Burp'ten alınmış çıktı değildir. Aynı anda arama ve filtre etkinse bir öğeyi hangi koşulun sakladığını tek tek devre dışı bırakarak ayır.

## Baseline ve troubleshooting

Önce değişikliksiz akışı tanı: hangi istek asıl işlemi yapıyor, hangisi görüntüleme veya arka plan güncellemesi? Daha sonra tek mesajı değiştir. Pozitif kontrol, beklenen bir alanın kontrollü değişmesidir; negatif kontrol, ilgisiz alanın sabit kalmasıdır. Yenilenen CSRF değeri, session expiry veya otomatik response modification alternatif açıklamalardır.

History'de tekrar yollanan Repeater isteğini arayıp bulamamak normal olabilir; Proxy geçmişi tüm araç günlüğü değildir. Logger bu boşluğu daha sonra tamamlar. Bir kayıt silindiyse view filter kaldırmak geri getirmez; önce eylemin “gizle” mi “sil” mi olduğunu belirle.

<details><summary>Alıştırmalar ve çözüm</summary>

1. Intercept off iken history artıyor; hata mı? Hayır, durdurma kapalıyken kayıt sürebilir.
2. POST yok görünüyor; sunucu sadece GET kullanıyor diyebilir misin? Filtre ve aramayı kaldırmadan bu sonuca gidilemez.
3. Yukarıdaki id=7→8 deneyine not yaz. “Hipotez: nesne yetkisi sunucuda kontrol edilmiyor; değişken: id; sabit: hesap/oturum; kanıt: dönen nesne ve sahiplik.” Sadece “200 aldım” notu hipotezi doğrulamaz.

</details>

İlgili eski not: Proxy Intercept ve HTTP History (bu derleme dışında)

## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Proxy intercept](https://portswigger.net/burp/documentation/desktop/tools/proxy/intercept-messages)
- [HTTP history](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history)
- [Filtering the HTTP history](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history/filter-settings)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/proxy/intercept-messages)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/proxy/http-history/filter-settings)
