---
id: ps-sfa89739c0a9f
title: Statik Sohbet Arşivinde Nesne Sahipliği ve Hesap Etkisi Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- PF03
- PF09
- PF10
kaynaklar:
- https://portswigger.net/web-security/access-control/lab-insecure-direct-object-references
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

# Statik Sohbet Arşivinde Nesne Sahipliği ve Hesap Etkisi Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/access-control/lab-insecure-direct-object-references) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Sohbet kayıtlarının dosya sisteminde tutulup statik URLlerle verilmesi, her dosyanın herkesçe okunabilmesi gerektiği anlamına gelmez. Kamu çözümü sıralı dosya adının başka transcripti seçmesini ve sahiplik kontrolü olmadan içeriğin okunmasını anlatır. Bu IDOR etkisi hassas bir sohbet içeriğine erişimdir; içeriğin parola barındırması hesap girişine uzanan ikinci etkiyi oluşturur. Veri modelinin genel çerçevesi BOLA ve IDOR (bu derleme dışında) notundadır.

## Kamu çözümünün açıklamalı akışı

1. Kaynak açıklaması normal sohbetten bir transcript oluşturulmasını ve bu kaydın dosya URLsiyle temsil edilmesini başlangıç işlevi olarak gösterir. Dosyanın konumu, sahibine ilişkin güvenilir bir yetki kararı değildir.
2. Kamu çözümünde dosya referansı başka sohbeti seçer ve o kaydın içeriği çağırana verilir. Sıralı adlar keşfi kolaylaştırır; fakat asıl eksik kontrol hangi aktörün hangi transcripti okuyabileceğidir.
3. Kaynak başka kullanıcının sohbetindeki parolanın o hesaba girişte kullanılmasını resmî bitişe bağlar. Bu not parola değerini veya dosya yolunu taşımaz. Dosya okuma ile kimlik geçişi ayrı kanıt düzeyleridir.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Aktörün oturumu, hedef nesnenin sahibi, istenen işlem ve işleme ait yetki kararı ayrı kaydedilir. Aşağıdaki kontroller açıklama amaçlı test tasarımıdır; bu görevde uygulanmadı.

**Pozitif kontrol:** Kullanıcı kendi sohbet transcriptini amaçlanan indirme yolu üzerinden okuyabilir. Kayıt sahibinin hangi oturum veya hesapla bağlı olduğu normal iş akışında tanımlanmalıdır.

**Negatif kontrol:** Başka kullanıcıya ait özel transcript aynı normal aktöre verilmemelidir. Dosya adını rastgele yapmak bu reddin uygulandığını göstermez; bilinen referansla da aynı politika gerekir.

## Yanlış pozitif ve alternatif açıklamalar

Herkese açık bir yardım transkripti veya ortak örnek dosya özel nesne ifşası sayılmaz. Dönen içeriğin hedefe ait olduğu ve erişimin paylaşım politikası dışında kaldığı ayrılmalıdır.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Transcript indirmesini sahiplik denetimli uygulama katmanından geçir; depolama yolunu doğrudan public erişime açma. Sırları sohbetlerde gereksiz saklamama ve ifşa olmuş parolayı yenileme yardımcı önlemlerdir; dosya authorization kontrolünün yerine geçmez.

## Yeniden test sınırı

Normal izinli kullanım korunurken bu labın negatif kontrolündeki aktör/nesne/işlem birleşimi reddedilmelidir. Hem yanıt verisi hem kalıcı iş sonucu kontrol edilir; burada yeniden test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

Sıralı dosya adlarını UUIDye çevirmek, özel sohbet kaydının yetkisiz okunmasını neden tek başına çözmez?

Bu değişiklik yalnız referansın tahmin edilmesini zorlaştırır. Bağlantı başka yoldan öğrenildiğinde server yine sahiplik kararı vermiyorsa içerik açılır. Güvenlik, dosya adının gizliliğinden bağımsız actor–transcript ilişkisine dayanmalıdır.

## Tamamlanma ve araç koşulu

Resmî kartın hedefi başka eğitim kullanıcısının parolasını sohbet kaydından bulmak ve o hesaba giriş yapmaktır. Sohbet dosyası indirilmedi veya hesaba giriş yapılmadı.

Kamu çözümünde tarayıcı ve bazı lablarda Burp ile gözlem anlatılır. Bu not araç komutu veya gönderilecek istek üretmez; canlı lab, login, launch, interception, hesap veya veri işlemi yapılmadı.

İlgili dersler: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF09 - API ve GraphQL Sözleşmesini Veri Akışıyla Okumak](../temeller/ps-pf09.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu lab kartı ve Solution gövdesi değerler redakte edilerek sonuna kadar okundu. Akış özgün Türkçe mekanizma açıklamasıdır; endpoint, payload, kullanıcı, parola, token veya oturum değeri aktarılmaz. Bağlı community medya yalnız listelendi, açılmadı. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (4) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/access-control/lab-insecure-direct-object-references)
