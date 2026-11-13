---
id: ps-s6c01bf1f69a1
title: GraphQL Kullanıcı Türünde Yanlış Alan Yayınını İncelemek Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A29-03
- A29-04
- PF03
kaynaklar:
- https://portswigger.net/web-security/graphql/lab-graphql-accidental-field-exposure
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A29-03](../academy/ps-a29-03.md), [A29-04](../academy/ps-a29-04.md), [PF03](../temeller/ps-pf03.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab yok  

# GraphQL Kullanıcı Türünde Yanlış Alan Yayınını İncelemek Çözümü

## Kaynak ile gözlemi ayır

[Resmî lab ve Solution](https://portswigger.net/web-security/graphql/lab-graphql-accidental-field-exposure) okundu. Bu not, çözümün özgün Türkçe açıklaması ve yorumudur; canlı tamamlanma kaydı değildir. [Spoilersız rehbere dön](../lab-rehberleri/ps-l6c01bf1f69a1.md).

## Kaynak akışı

Public çözüm login isteğini Repeater’a taşıyıp şemayı inceler ve sorguları site map’e ekler. getUser sorgusunun kullanıcı nesnesini ID ile seçtiği ve credential alanları sunabildiği görülür. Kaynaktaki varsayılan 0 değeri kayıt döndürmez; bu laboratuvarda yönetici ID 1 olarak belirtilmiştir. Resmî son koşul, labdaki yönetici hesabıyla girip belirtilen eğitim kullanıcısını kaldırmaktır. Burada hesap açılmadı, credential okunmadı ve kullanıcı silinmedi.

## Mekanizma ve güven sınırı

Kök sorun “getUser adlı alan var” değildir. Kullanıcı türündeki hassas alanların yanlış yayınlanması ve bu veriye erişim kararının eksik olmasıdır. Kimlik doğrulama için alınan bir parolanın okuma API’sinde geri verilmesi ayrı bir tasarım hatasıdır. GraphQL ID scalar tipi sahiplik veya rol kontrolü yapmaz.

## Öğretim örneğine aktar

Özgün inceleme tablosunda alanları public profile, özel profil ve authentication sırrı olarak ayır. Bir kullanıcıya ait title veya displayName ile parolayı aynı serileştirme listesine koyma. A29-04’ün editorNote örneği alan bazlı sınırı hassas hesap verisi olmadan öğretir.

## Başarısız sonuç ve yanlış pozitif

Bir şema açıklamasında password kelimesinin bulunması gerçek parola değerinin döndüğünü kanıtlamaz. Null sonuç yanlış ID, bulunmayan kayıt veya ret politikası olabilir. Yanıtın administrator etiketi taşıması da o oturumun fiilen yönetici olarak işlem yapabildiği anlamına gelmez.

## Düzeltme ve yeniden test

Credential alanlarını okuma sözleşmesinden kaldır; parola saklama ve doğrulama mekanizması ayrı tasarlansın. Nesne/alan yetkisini ortak iş katmanında uygula. Yeniden test hassas alanın hiçbir normal kullanıcı yolundan dönmemesini ve izinli profil işlevlerinin sürmesini kapsar.

İzinli normal kontrol ile ret beklenen kontrol aynı test kaydında bulunmalıdır. Bir güvenlik ayarının değişmesi kendi başına son uygulama davranışının düzeldiğini kanıtlamaz. Ekran mesajı, GraphQL data/errors ve kalıcı iş durumu ayrı kanıt katmanlarıdır.

## Alıştırmanın açıklaması

Hayır. Şema keşfi zorlaşmış olabilir; veri erişim yolu ve hassas alan yayını değişmemiştir.

İlgili dersler: [A29-03 - GraphQL Şemasını Görmek ile Veri İfşasını Ayırmak](../academy/ps-a29-03.md) · [A29-04 - GraphQL Nesne ve Alan Yetkisini Resolver Yolunda İzlemek](../academy/ps-a29-04.md) · [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md)

**Durum:** Kaynak temelli çözüm hazırlandı; canlı lab doğrulanmadı. A29-02’nin 12 süreç içi dil testi, bu labın authentication, HTTP, hız sınırı veya browser koşullarını çalıştırmaz. Kaynakta anlatılan sır, parola ve oturum değerleri kasaya taşınmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/graphql/lab-graphql-accidental-field-exposure)
