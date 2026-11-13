---
id: ps-b07
title: Repeater gruplarında sıra bağlantı ve paralellik
tur: ders
seviye: orta
on_kosullar:
- B06
- PF08
- PF11
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/tools/repeater/send-group
- https://portswigger.net/burp/documentation/desktop/settings/tools/repeater
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Community / Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B06](ps-b06.md), [PF08](../temeller/ps-pf08.md), [PF11](../temeller/ps-pf11.md)

**Seviye:** orta  
**Edition:** Community / Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Repeater gruplarında sıra bağlantı ve paralellik

## Hedef

[B06 - Repeater ile tek değişkenli istek deneyi](ps-b06.md) tek istek yönteminden sonra aynı istek grubunu üç farklı gönderim düzeninde düşün. Bağlantı ömrü ve eşzamanlı işlem temelini bilmek gerekir. Sıralı gönderim ile paralel gönderim aynı güvenlik özelliğini sınamaz.

## Üç düzenin deney anlamı

Grup oluşturup sekmeleri eklemek, toplu gönderim için hazırlıktır. **Single connection sequence**, istekleri tek bağlantıda sırayla yollar; **separate connections sequence** her isteğe ayrı bağlantı kullanır; **parallel** isteklerin tamamlanma zamanlarını yakınlaştırır. Sıralı grupta boş veya WebSocket sekmesi bulunmamalı; tek bağlantı ayrıca aynı hedef ve aynı HTTP sürümü gerektirir. [Grup gönderimi](https://portswigger.net/burp/documentation/desktop/tools/repeater/send-group).

Öğretim senaryosu: `/training/open`, `/training/read`, `/training/close` çağrıları sıraya bağlı bir oturum işidir. Bunları paralel yollamak “aynı testi hızlandırmak” değildir; read çağrısı open tamamlanmadan çalışabilir. Buna karşılık tek kullanımlık yerel kuponu iki eşzamanlı isteğin tüketip tüketmediğini araştırmak başka bir hipotezdir. Önce bir istekle başarılı tüketim, sonra seri iki istekte ikincinin reddi, en son sınırlı paralel çift planlanır.

## Senkronizasyon eşzamanlı iş etkisini garanti etmez

HTTP/1 paralelliğinde son bayt senkronizasyonu; HTTP/2+ için tek paket yaklaşımı belgeleniyor. Bu, ağdaki zaman farkını azaltmaya çalışır; sunucunun iş parçacığı, kilit ve transaction sırasını gözlemlemeden iç işlemlerin aynı anda gerçekleştiği söylenmez. Yanıtların geliş sırası da veri tabanı commit sırası değildir.

Paralel grup aynı host/port/taşıma koşulunu ister; projenin HTTP/1 keep-alive ayarı kapalı olmalıdır. Macro istekleri paralel gönderilmez, çünkü eşzamanlamayı bozabilir. Cookie/CSRF yenilemesi gereken bir akışı bu sınıra göre önceden hazırlamak gerekir. Bu sınırlılıkları “race yok” sonucu sanma.

## Bağlantı kontrolü ve yanlış pozitif

Tek bağlantı bağlantı-kurulum gürültüsünü azaltabilir, fakat sunucunun ilk istek için farklı davranmasını da görünür kılabilir. Repeater bağlantı yeniden kullanımı project ayarıdır; HTTP/2 reuse seçimi de sonucu etkileyebilir. [Connections ayarları](https://portswigger.net/burp/documentation/desktop/settings/tools/repeater#connections).

Sentetik kupon deneyinde pozitif kontrol bir kez tüketimin kayda geçmesi; negatif kontrol seri tekrarda toplam tüketimin bir kalmasıdır. Paralel iki 200 yanıt, toplam kredi artmıyorsa aynı başarı ekranının tekrarı olabilir. Asıl oracle işlem sonrası bakiye veya tekil tüketim kaydıdır. Limitli çiftte sinyal yoksa sonsuz paralellik üretmek yerine hipotez ve state hazırlığını gözden geçir.

<details><summary>Alıştırmalar ve çözüm</summary>

1. Aynı grubun bir sekmesi HTTP/1, diğeri HTTP/2. Tek bağlantılı sıra uygun mu? Belgelenen aynı sürüm koşuluna uymaz.
2. İki 200 döndü; çift tüketim kanıtlandı mı? Kalıcı iş etkisi ve seri negatif kontrol olmadan hayır.
3. Üç aşamalı kontrollü planı yaz. Yeni sentetik kuponla tek istek baseline; başka taze kuponla seri çift; üçüncü taze kuponla paralel çift. Her turda başlangıç durumu eşdeğer olmalıdır, yoksa tüketilmiş state sonucu çarpıtır.

</details>


## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Sending grouped HTTP requests](https://portswigger.net/burp/documentation/desktop/tools/repeater/send-group)
- [Repeater settings](https://portswigger.net/burp/documentation/desktop/settings/tools/repeater)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/repeater/send-group)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/tools/repeater)
