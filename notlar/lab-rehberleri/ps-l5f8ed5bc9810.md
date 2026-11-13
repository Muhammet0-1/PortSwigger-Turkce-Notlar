---
id: ps-l5f8ed5bc9810
title: GraphQL Liste Görünürlüğü ile Özel Alan Erişimini Ayırmak
tur: lab rehberi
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
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A29-01](../academy/ps-a29-01.md), [A29-03](../academy/ps-a29-03.md), [A29-04](../academy/ps-a29-04.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# GraphQL Liste Görünürlüğü ile Özel Alan Erişimini Ayırmak

## Lab kartı ve hedef

**Resmî başlık:** Accessing private GraphQL posts  
**Seviye:** APPRENTICE  
**Kaynak:** [Kamu açıklaması ve çözümü](https://portswigger.net/web-security/graphql/lab-graphql-reading-private-posts)

Labın blog sayfasında gizli bir yazı ve bu yazıya ait gizli parola vardır. Resmî tamamlanma koşulu, gizli yazıyı bulup ilgili parolayı labın Submit solution alanına sunmaktır. Liste görünürlüğünü, alan değerine erişimi ve teslimi ayrı kanıtlar olarak değerlendir; bu notta parola değeri yoktur.

Ön koşullar: [A29-01 - GraphQL Şema Seçim Kümesi ve Resolver Akışı](../academy/ps-a29-01.md) · [A29-03 - GraphQL Şemasını Görmek ile Veri İfşasını Ayırmak](../academy/ps-a29-03.md) · [A29-04 - GraphQL Nesne ve Alan Yetkisini Resolver Yolunda İzlemek](../academy/ps-a29-04.md)

## Çözüme geçmeden düşün

1. UI listesinin hangi GraphQL alanından geldiğini biliyor musun?
2. Eksik bir ID için başka hangi açıklamalar var?
3. Bir şema alanının görünmesi ile değerinin okunması arasında hangi kanıt eksik?

## Kanıt planı

İzinli görünür bir yazı pozitif kontroldür. Listede olmayan bir ID yalnız hipotez üretir; tek nesne isteğinde veri dönmesi ve ilgili alanın görünürlük politikası ayrıca değerlendirilir. Veri kaydını görmeden sadece sıra numarası boşluğunu ifşa diye kaydetme.

Bir değişiklikte metot, path, GraphQL belgesi, operationName, variables, oturum ve sonuç alanlarını ayrı kaydet. Şema doğrulama hatasını resolver sonucu gibi yorumlama. Kullanıcının öğrenme ve Academy hesabı ilerlemesi bu planla değişmez.

## Artan ipuçları

> **Tip:** İpucu 1
> Önce blog sayfasının normal sorgusunu ve response alanlarını oku.

> **Tip:** İpucu 2
> Liste sorgusunun görünürlük kararı ile tek yazı sorgusunun kararını karşılaştır.

> **Tip:** İpucu 3
> Şemada görünen alanları, UI sorgusunun seçtiği alanlarla karşılaştır.

## Öğrenme kontrolü

Yazının ID boşluğunu gördün, fakat yazıya veya özel alana erişmedin. Bulguyu nasıl adlandırırsın?

Önce kendi gerekçeni yaz; sonra [Ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s5f8ed5bc9810.md) oku. Bir labın tamamlanma koşulu ile burada gerçekten doğruladığımız dar mekanizma farklı olabilir.

## Araç ve durum

Burp Community/Professional HTTP history, Repeater ve GraphQL editörü temel manuel akış içindir. Scanner ve otomatik CSRF PoC generator Professional özellikleridir; kullanıcının lisansı varsayılmadı. Kaynaktaki belirli otomatik özellik elle incelemenin veya browser kanıtının yerine geçmez.

Kamu lab gövdesi ve Solution okundu; bağlantılı community videoları izlenmedi. Rehber yazıldı. Canlı lab, gerçek oturum veya hesap işlemi yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/graphql/lab-graphql-reading-private-posts)
