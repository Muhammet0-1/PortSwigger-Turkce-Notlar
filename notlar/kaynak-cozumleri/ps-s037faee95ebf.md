---
id: ps-s037faee95ebf
title: Hesap Seçicisinin Nesne Sahipliği Denetimi Yerine Geçmesi Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- PF03
- PF09
- PF10
kaynaklar:
- https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter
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

# Hesap Seçicisinin Nesne Sahipliği Denetimi Yerine Geçmesi Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Normal kullanıcı authentication kontrolünü geçse bile yalnız kendisine izin verilen hesap verisini okuyabilmelidir. Bu labda hesap sayfasının seçicisi istemciden gelir ve seçilen hesabın sahibinin aktif principal ile ilişkisi denetlenmez. Sonuç aynı rol düzeyindeki başka hesaba ait hassas alanın okunmasıdır; yönetici rolü kazanılması gerekmez. Genel model BOLA ve IDOR (bu derleme dışında) notundaki nesne–aktör–işlem ilişkisine karşılık gelir.

## Kamu çözümünün açıklamalı akışı

1. Kamu çözümü normal hesabın kendi sayfasında bulunan hesap seçicisini ve erişilebilir veriyi başlangıç olarak açıklar. Kimlik doğrulayan session ile hangi nesnenin okunacağını belirleyen referans farklı girdilerdir.
2. Kaynak aynı principal altında başka hesap seçildiğinde o hesaba ait API alanının döndüğünü gösterir. Bu, yalnız sayfa başlığının değişmesine göre daha dar ve somut bir veri erişim etkisidir.
3. Labın bitişi ilgili anahtarın çözüm olarak teslimidir. Not yalnız bu resmî koşulu kaydeder; gerçek veya temsilî anahtar değeri içermez. Referansın istemcide bulunması normal olabilir, eksik olan nesne sahipliği politikasıdır.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Aktörün oturumu, hedef nesnenin sahibi, istenen işlem ve işleme ait yetki kararı ayrı kaydedilir. Aşağıdaki kontroller açıklama amaçlı test tasarımıdır; bu görevde uygulanmadı.

**Pozitif kontrol:** Normal hesap kendi hesap sayfasını ve izin verilen kendi alanlarını okuyabilir. Aynı veri nesnesinin hangi kullanıcıya ait olduğu kaynak kartındaki aktör ilişkisiyle açık tutulur.

**Negatif kontrol:** Aynı principal başka kullanıcıya ait özel hesabın hassas alanlarını alamamalıdır. Var olmayan bir kimliğin hata vermesi sahiplik kontrolünün uygulandığını kanıtlamaz.

## Yanlış pozitif ve alternatif açıklamalar

Genel örnek anahtar, ortak test değeri, public hesap verisi veya eski cache yanlış kullanıcı etkisi gibi görünebilir. Nesne sahibi ve alanın gerçekten özel olması birlikte değerlendirilir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Hesap sorgusunu güvenilir principalın izinli nesne kümesine bağla; her nesne erişiminde ownership veya açık paylaşım kuralını uygula. Hassas alanları yalnız ihtiyacı olan görünümde döndür; referansın biçimini gizlemeyi izin kontrolü yerine kullanma.

## Yeniden test sınırı

Normal izinli kullanım korunurken bu labın negatif kontrolündeki aktör/nesne/işlem birleşimi reddedilmelidir. Hem yanıt verisi hem kalıcı iş sonucu kontrol edilir; burada yeniden test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

Aynı rolü taşıyan iki kullanıcının hesapları arasında sınır neden hâlâ gereklidir?

Rol, hangi işlem sınıfının yapılabileceğini; sahiplik ilişkisi, işlemin hangi nesne üzerinde yapılabileceğini belirler. İki normal hesabın aynı rolde olması özel hesap bilgilerinin paylaşılmasına izin vermez.

## Tamamlanma ve araç koşulu

Resmî kartın hedefi belirtilen başka eğitim kullanıcısının API anahtarını elde etmek ve lab çözümü olarak sunmaktır. Anahtar okunmadı, saklanmadı veya gönderilmedi.

Kamu çözümünde tarayıcı ve bazı lablarda Burp ile gözlem anlatılır. Bu not araç komutu veya gönderilecek istek üretmez; canlı lab, login, launch, interception, hesap veya veri işlemi yapılmadı.

İlgili dersler: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF09 - API ve GraphQL Sözleşmesini Veri Akışıyla Okumak](../temeller/ps-pf09.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu lab kartı ve Solution gövdesi değerler redakte edilerek sonuna kadar okundu. Akış özgün Türkçe mekanizma açıklamasıdır; endpoint, payload, kullanıcı, parola, token veya oturum değeri aktarılmaz. Bağlı community medya yalnız listelendi, açılmadı. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter)
