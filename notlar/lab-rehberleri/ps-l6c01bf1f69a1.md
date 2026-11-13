---
id: ps-l6c01bf1f69a1
title: GraphQL Kullanıcı Türünde Yanlış Alan Yayınını İncelemek
tur: lab rehberi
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
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A29-03](../academy/ps-a29-03.md), [A29-04](../academy/ps-a29-04.md), [PF03](../temeller/ps-pf03.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# GraphQL Kullanıcı Türünde Yanlış Alan Yayınını İncelemek

## Lab kartı ve hedef

**Resmî başlık:** Accidental exposure of private GraphQL fields  
**Seviye:** PRACTITIONER  
**Kaynak:** [Kamu açıklaması ve çözümü](https://portswigger.net/web-security/graphql/lab-graphql-accidental-field-exposure)

Labın kullanıcı yönetimi GraphQL üzerinden çalışır ve API kullanıcı credential alanlarını yanlış biçimde açığa çıkarabilir. Kaynağın son koşulu, labın yönetici hesabıyla giriş yapıp kartta belirtilen eğitim kullanıcısını kaldırmaktır. Alanın şemada görünmesi, değerin okunması ve yönetici işlemi ayrı aşamalardır; gerçek credential değerleri bu rehberde tutulmaz.

Ön koşullar: [A29-03 - GraphQL Şemasını Görmek ile Veri İfşasını Ayırmak](../academy/ps-a29-03.md) · [A29-04 - GraphQL Nesne ve Alan Yetkisini Resolver Yolunda İzlemek](../academy/ps-a29-04.md) · [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md)

## Çözüme geçmeden düşün

1. Normal login işlemi query mi mutation mı?
2. Kullanıcı türündeki hangi alanlar iş akışının gerçekten ihtiyacı?
3. Nesne ID biçiminin geçerli olması kimin verisinin dönebileceğini belirler mi?

## Kanıt planı

İlk baseline normal hesap akışının hangi mutation ve alanları kullandığıdır. Yetki beklenen bağlamı, dönen kullanıcı nesnesini ve hassas alanın gerçekten yanıt içinde bulunmasını ayrı kaydet. Gerekli kanıtı değerleri kasaya kopyalamadan alan adı, aktör ve sonuç kategorisiyle özetle.

Bir değişiklikte metot, path, GraphQL belgesi, operationName, variables, oturum ve sonuç alanlarını ayrı kaydet. Şema doğrulama hatasını resolver sonucu gibi yorumlama. Kullanıcının öğrenme ve Academy hesabı ilerlemesi bu planla değişmez.

## Artan ipuçları

> **Tip:** İpucu 1
> Normal My account akışının HTTP history kaydını incele.

> **Tip:** İpucu 2
> Şema görünürlüğünden üretilen site map düğümlerini başarı kanıtı saymadan oku.

> **Tip:** İpucu 3
> Kullanıcıyı seçen argüman ile dönen alanların hassasiyetini ayrı değerlendir.

## Öğrenme kontrolü

Sadece introspection kapatıldı, getUser’in bilinen sorgusu aynı alanları döndürmeye devam ediyor. Sorun kapandı mı?

Önce kendi gerekçeni yaz; sonra [Ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s6c01bf1f69a1.md) oku. Bir labın tamamlanma koşulu ile burada gerçekten doğruladığımız dar mekanizma farklı olabilir.

## Araç ve durum

Burp Community/Professional HTTP history, Repeater ve GraphQL editörü temel manuel akış içindir. Scanner ve otomatik CSRF PoC generator Professional özellikleridir; kullanıcının lisansı varsayılmadı. Kaynaktaki belirli otomatik özellik elle incelemenin veya browser kanıtının yerine geçmez.

Kamu lab gövdesi ve Solution okundu; bağlantılı community videoları izlenmedi. Rehber yazıldı. Canlı lab, gerçek oturum veya hesap işlemi yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/graphql/lab-graphql-accidental-field-exposure)
