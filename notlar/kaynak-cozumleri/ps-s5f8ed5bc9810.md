---
id: ps-s5f8ed5bc9810
title: GraphQL Liste Görünürlüğü ile Özel Alan Erişimini Ayırmak Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A29-01
- A29-03
- A29-04
kaynaklar:
- https://portswigger.net/web-security/graphql/lab-graphql-reading-private-posts
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A29-01](../academy/ps-a29-01.md), [A29-03](../academy/ps-a29-03.md), [A29-04](../academy/ps-a29-04.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab yok  

# GraphQL Liste Görünürlüğü ile Özel Alan Erişimini Ayırmak Çözümü

## Kaynak ile gözlemi ayır

[Resmî lab ve Solution](https://portswigger.net/web-security/graphql/lab-graphql-reading-private-posts) okundu. Bu not, çözümün özgün Türkçe açıklaması ve yorumudur; canlı tamamlanma kaydı değildir. [Spoilersız rehbere dön](../lab-rehberleri/ps-l5f8ed5bc9810.md).

## Kaynak akışı

Kaynak çözüm blog akışındaki POST /graphql/v1 isteğini inceler. Liste içindeki sıra boşluğunu tek yazı sorgusuyla ilişkilendirir; bu labda ilgili yazı ID 3 olarak verilmiştir. Şema incelemesi BlogPost üzerinde postPassword alanını gösterir. Repeater Query/Variables panellerinde ilgili yazı seçilip bu alan istendiğinde kaynak çözümünün beklediği değer elde edilir; labın Submit solution alanına girilmesi tamamlanma koşuludur. Bu görevde değer alınmadı, saklanmadı veya gönderilmedi.

## Mekanizma ve güven sınırı

Bir listenin kaydı gizlemesi, doğrudan nesne yolunun veya özel alanın otomatik korunması değildir. Yetki kontrolü veri seçilen bütün yollarda tutarlı uygulanmalıdır. Introspection keşfe yardımcıdır; asıl bilgi etkisi yetkisiz bağlamın alan değerini almasıdır.

## Öğretim örneğine aktar

Temsilî kütüphane eşlemesi: katalog listesi yalnız yayımlanmış kitapları döndürürken book(id:) aynı politikayı uygulamazsa taslak görünürlüğü ayrışır. Buna editorNote seçimi eklenirse nesne ve alan politikası ayrı sınanır. A29-04 bu şemayı tasarım örneği olarak verir; mevcut A29-02 şemasına eklenmiş veya test edilmiş değildir.

## Başarısız sonuç ve yanlış pozitif

Yanlış variables değeri, eski operationName, bulunmayan kayıt ve seçilmemiş alan aynı boş yanıtı verebilir. Introspection hatası ile alanın yetki nedeniyle reddedilmesini ayır. Bir yazının public olarak erişilebilir olması tasarım kararıysa yalnız listede görünmemesi güvenlik ihlali sayılmaz.

## Düzeltme ve yeniden test

Liste ve tekil nesne yolu aynı yayın/erişim politikasına bağlanır. Özel alanlar ayrıca korunur veya API şemasından kaldırılır. Yeniden testte normal açık yazı okunurken yasak kayıt/alan görünmemeli; sadece introspection kapatılması yeterli sayılmamalıdır.

İzinli normal kontrol ile ret beklenen kontrol aynı test kaydında bulunmalıdır. Bir güvenlik ayarının değişmesi kendi başına son uygulama davranışının düzeldiğini kanıtlamaz. Ekran mesajı, GraphQL data/errors ve kalıcı iş durumu ayrı kanıt katmanlarıdır.

## Alıştırmanın açıklaması

Bir keşif hipotezi. Kayıt varlığı, görünürlük politikası ve yetkisiz veri erişimi henüz gösterilmedi.

İlgili dersler: [A29-01 - GraphQL Şema Seçim Kümesi ve Resolver Akışı](../academy/ps-a29-01.md) · [A29-03 - GraphQL Şemasını Görmek ile Veri İfşasını Ayırmak](../academy/ps-a29-03.md) · [A29-04 - GraphQL Nesne ve Alan Yetkisini Resolver Yolunda İzlemek](../academy/ps-a29-04.md)

**Durum:** Kaynak temelli çözüm hazırlandı; canlı lab doğrulanmadı. A29-02’nin 12 süreç içi dil testi, bu labın authentication, HTTP, hız sınırı veya browser koşullarını çalıştırmaz. Kaynakta anlatılan sır, parola ve oturum değerleri kasaya taşınmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/graphql/lab-graphql-reading-private-posts)
