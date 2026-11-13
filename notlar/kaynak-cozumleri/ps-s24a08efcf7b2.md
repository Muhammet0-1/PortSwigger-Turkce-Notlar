---
id: ps-s24a08efcf7b2
title: Cross Site WebSocket Bağlantısında Geçmiş Mesaj ve Aktör Kanıtı Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A20-01
- A20-03
- B72
kaynaklar:
- https://portswigger.net/web-security/websockets/cross-site-websocket-hijacking/lab
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab doğrulanmadı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A20-01](../academy/ps-a20-01.md), [A20-03](../academy/ps-a20-03.md), [B72](../burp/ps-b72.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab doğrulanmadı  

# Cross Site WebSocket Bağlantısında Geçmiş Mesaj ve Aktör Kanıtı Çözümü

## Kaynak çözümü ve uygulama kanıtı

[Resmî lab ve Solution](https://portswigger.net/web-security/websockets/cross-site-websocket-hijacking/lab) okundu. Aşağıdaki akış kaynağın kısa özgün açıklamasıdır; başarılı canlı lab kaydı değildir. [Spoilersız rehbere dön](../lab-rehberleri/ps-l24a08efcf7b2.md).

## Kaynak akışı

Resmî çözüm normal chat ve sayfa yenilemede READY komutunun geçmişi getirdiğini belirler. Tahsisli exploit sayfası üzerinden lab socket'i açılır; dönen mesajlar yalnız labın izin verdiği kendi exploit/Collaborator altyapısına taşınır. Kaynak önce kendi geçmişiyle kontrol, sonra eğitim aktörüne teslim aşamasını ayırır. Labın son koşulu geçmişte bulunan sentetik hesap bilgisinin ilgili lab hesabında kullanılmasıdır. Burada bağlantı, callback, credential toplama veya giriş işlemi yapılmadı.

## Mekanizma ve güven sınırı

Başka origin'deki script, uygun oturumla kabul edilen socket üzerinden uygulama mesajlarını okuyup gönderebilirse etki iki yönlü olabilir. Cookie metnini doğrudan okuyabilmek şart değildir. Bununla birlikte token alanının yokluğu tek başına yeterli değildir: Origin politikası, cookie koşulları ve server mesaj davranışı birlikte değerlendirilir. A17 CORS testi bu lab için yerine geçen kanıt değildir.

Özgün veri akışı sorusu: hangi bileşen bir sonraki bileşene taşıdığı değerin güvenilir olduğunu varsaydı? Bağlantı kabulünü içerik doğrulamasıyla, içerik kabulünü diğer aktörün son durumuyla eşitleme. Kaynağın tamamlanma koşulu ile senin kaydettiğin minimum gözlem aynı kapsamda olmayabilir.

## Başarısız sonucu ayır

Kaynak mesajların callback olarak farklı sırada ulaşabileceğini belirtir; callback sırasından sohbet sırası uydurma. Kullanıcının kendi geçmişini eğitim aktörünün verisiyle karıştırma. Kaynak firewall notu lab etkileşimlerini tahsisli altyapıyla sınırlar; dış sistem adreslerini denemek bu rehberin parçası değildir. Community video çözümleri burada izlenmedi.

Bir console hatası, handshake ret yanıtı ve sessiz bağlantı kapanması aynı olay değildir. Deney günlüğünde önce normal baseline'ı, ardından değişen koşulu ve sonucu belirt. Tek başarılı örnekten bütün runtime veya proxy uygulamaları için evrensel sonuç çıkarma.

## Kök düzeltme ve yeniden test

Handshake'te dar Origin politikası ve uygun CSRF/oturum tasarımı kullan; her uygulama komutunda veri ve işlem yetkisini koru. WSS'e geçmek veya CORS header'ı eklemek tek başına CSWSH düzeltmesi değildir. Oturum sona erdiğinde uzun ömürlü socket'in davranışını ayrıca tanımla; yeniden testte normal pano/chat işlevi çalışırken izinsiz origin'in oturum bağlamında mesaj okuyamaması beklenir.

## Alıştırmanın açıklamalı cevabı

Hayır. Repeater keyfî header düzenleyebilen farklı bir istemcidir. Browser'ın gerçek origin ve cookie koşulları altında bağlantı kurduğu ve ilgili uygulama etkisine ulaştığı ayrıca gösterilmelidir.

İlgili dersler: [A20-01 - WebSocket Bağlantı Mesaj ve Uygulama Durumunu Ayırmak](../academy/ps-a20-01.md) · [A20-03 - Cross Site WebSocket Hijacking İçin Origin ve Oturum Modeli](../academy/ps-a20-03.md) · [B72 - WebSocket handshake ile bağlantı ve uygulama kimliğini ayırmak](../burp/ps-b72.md)

**Durum:** Kaynak temelli çözüm hazırlandı. Canlı lab, browser WebSocket ve kullanıcı hesap ilerlemesi doğrulanmadı. Cookie, parola veya kişisel sohbet kaydedilmedi. Yerel AP04 DOM deneyi ve A17 CORS deneyi kendi dar kapsamlarında kalır.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/websockets/cross-site-websocket-hijacking/lab)
