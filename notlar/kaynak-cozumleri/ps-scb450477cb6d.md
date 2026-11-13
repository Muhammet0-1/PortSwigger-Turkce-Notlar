---
id: ps-scb450477cb6d
title: GUID Keşfi ile Nesne Yetkisinin Bağımsızlığı Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- PF03
- PF09
- PF10
kaynaklar:
- https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF03](../temeller/ps-pf03.md), [PF09](../temeller/ps-pf09.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# GUID Keşfi ile Nesne Yetkisinin Bağımsızlığı Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

GUID gibi tahmin edilemez referanslar denemeyle keşfi zorlaştırabilir; bilinen referans üzerinde izin kararı vermez. Kamu çözümü hedef kullanıcının kimliğini public yazar ilişkisi üzerinden öğrenir ve özel hesap görünümünün bu referansa ayrıca ownership kontrolü uygulamadığını açıklar. Public profil ilişkisini göstermek tek başına kusur değildir. Eksik sınır, keşfedilen referansın özel nesneye erişirken yeniden yetkilendirilmemesidir.

## Kamu çözümünün açıklamalı akışı

1. Kaynak metin bir public içerik ile onu yayımlayan kullanıcı arasındaki ilişkiyi izleyerek hesap kimliğinin öğrenilebildiğini anlatır. Burada tahmin saldırısından çok uygulamanın zaten yayımladığı bir nesne ilişkisi söz konusudur.
2. Normal oturumun kendi hesabına erişmesiyle başka GUIDin seçtiği hesabın okunması karşılaştırılır. Kimliğin karmaşık olması, serverın seçilen hesaba ait veriyi çağırana vermesini meşru kılmaz.
3. Kamu çözümü hedef hesabın API anahtarının elde edilip teslim edilmesini bitiş sayar. Bu not public kimlik keşfi, özel veri erişimi ve teslimi ayrı tutar; hiçbir GUID veya anahtar değeri oluşturmaz.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Aktörün oturumu, hedef nesnenin sahibi, istenen işlem ve işleme ait yetki kararı ayrı kaydedilir. Aşağıdaki kontroller açıklama amaçlı test tasarımıdır; bu görevde uygulanmadı.

**Pozitif kontrol:** Public yazar profili public alanlarını göstermeye devam eder; normal kullanıcı kendi özel hesap alanlarını okuyabilir. Bu iki farklı görünümün erişim politikası ayrı tanımlanır.

**Negatif kontrol:** Public bir ilişkiden öğrenilen başka hesap GUIDi, normal kullanıcıya o hesabın özel API alanını vermemelidir. GUIDin bulunamaması yetkilendirmenin doğru olduğunu göstermez.

## Yanlış pozitif ve alternatif açıklamalar

Public profilin görülmesi tek başına hassas veri ifşası değildir. Yanlış yazar eşlemesi, testte paylaşılan hesap veya yalnız public alanların döndürülmesi etkiyi değiştirebilir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

GUIDi nesne referansı olarak kullan; özel kaynak erişimini principal/ownership politikasıyla sınırla. Public ve private veri modellerini ayır. Kimlik sızıntısını tek başına yamamak yerine bilinen kimlikle yapılan yetkisiz erişimi reddet.

## Yeniden test sınırı

Normal izinli kullanım korunurken bu labın negatif kontrolündeki aktör/nesne/işlem birleşimi reddedilmelidir. Hem yanıt verisi hem kalıcı iş sonucu kontrol edilir; burada yeniden test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

Public bir nesne kimliğinin öğrenilmesi güvenli tasarımda neden özel hesap verisine erişim izni doğurmaz?

Kimlik yalnız nesneyi seçer; erişim hakkı actor ile nesne arasındaki güvenilir ilişkiden gelir. Public paylaşım yalnız ilgili alan ve işleme aittir. Aynı kimliği kullanan private görünüm kendi izin kararını vermelidir.

## Tamamlanma ve araç koşulu

Resmî kartın hedefi belirtilen eğitim kullanıcısının GUID kimliğini bulmak, ardından o hesabın API anahtarını elde edip çözüm olarak sunmaktır. Kimlik araması veya anahtar alma yapılmadı.

Kamu çözümünde tarayıcı ve bazı lablarda Burp ile gözlem anlatılır. Bu not araç komutu veya gönderilecek istek üretmez; canlı lab, login, launch, interception, hesap veya veri işlemi yapılmadı.

İlgili dersler: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF09 - API ve GraphQL Sözleşmesini Veri Akışıyla Okumak](../temeller/ps-pf09.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu lab kartı ve Solution gövdesi değerler redakte edilerek sonuna kadar okundu. Akış özgün Türkçe mekanizma açıklamasıdır; endpoint, payload, kullanıcı, parola, token veya oturum değeri aktarılmaz. Bağlı community medya yalnız listelendi, açılmadı. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids)
