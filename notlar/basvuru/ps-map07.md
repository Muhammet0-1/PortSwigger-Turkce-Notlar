---
id: ps-map07
title: Terimler Sözlüğü
tur: başvuru
seviye: null
on_kosullar: []
kaynaklar: []
kaynak_kontrol_tarihi: null
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: ilerleme kaydı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Kaynak notundaki geçmiş doğrulama:** ilerleme kaydı  

# Terimler Sözlüğü

| Terim | Çalışma anlamı | Karıştırılmaması gereken |
|---|---|---|
| Baseline | Normal akışın karşılaştırma başlangıcı | Tek seferlik herhangi bir yanıt |
| Güven sınırı | Veriyi/kararı denetleyen tarafın değiştiği yer | Yalnız network sınırı |
| Source / sink | Girdinin geldiği yer / güvenlik açısından önemli kullanımı | Her source-sink yolunun açık olduğu iddiası |
| Encoding | Verinin temsil dönüşümü | Şifreleme veya izin denetimi |
| Parser ayrışması | Bileşenlerin aynı veriyi farklı yorumlaması | Tek başına etki kanıtı |
| Authentication | Kimlik iddiasını doğrulama | Nesne/işlev izni |
| Authorization | Kim/ne üzerinde/hangi koşulda işlem yapabilir | Giriş yapmış olmak |
| Session | Ardışık isteklerin uygulama bağlamı | Tek cookie'nin bütün state olduğu varsayımı |
| Origin | Tarayıcı güven modelindeki scheme/host/port bağlamı | Site veya DNS kaydı |
| Site | SameSite kararlarında kullanılan daha geniş bağlam | Same-origin garantisi |
| OAST | Dış etkileşim üzerinden test gözlemi | Callback'in bütün etki zincirini kanıtlaması |
| Invariant | Geçerli her durumda korunacak koşul | Yalnız ilk istek doğrulaması |
| Oracle | Testte beklenen/istenmeyen davranışı ayıran ölçüt | Programın sadece hata vermemesi |
| Kaynak temelli çözüm | Okunan açıklamadan özgün öğretim üretimi | Labı gerçekten çözmek |
| Regresyon | Bilinen hata davranışının geri dönmesini yakalayan kontrol | Aynı uygulama kodunu testte tekrarlamak |
| Edition | Ürünün özellik/lisans bileşimi | Aynı isimli her araca ücretsiz erişim |

Bu sözlük öğretim boyunca derin derslere bağlanarak genişler. Temel katman örnekleri PF01/PF02; ürün karşılıkları Burp derslerinde; vaka kullanımları araştırma/lab rehberlerindedir. Genel referans olarak mevcut Web Uygulama ve Tarayıcı Güvenliği (bu derleme dışında) ve Burp Suite (bu derleme dışında) notlarına başvur.


## Kaynak bağlantıları

Bu sayfa derlemenin özgün başvuru/alıştırma bölümüdür; ilgili derslerin kaynaklarına bakın.
