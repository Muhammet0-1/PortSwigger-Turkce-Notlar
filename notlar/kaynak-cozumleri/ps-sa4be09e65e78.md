---
id: ps-sa4be09e65e78
title: Rol Atama Onayında Önceki Adımların Yetkisinin Varsayılması Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/access-control/lab-multi-step-process-with-no-access-control-on-one-step
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Rol Atama Onayında Önceki Adımların Yetkisinin Varsayılması Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/access-control/lab-multi-step-process-with-no-access-control-on-one-step) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Çok adımlı işlemde ilk ekrana erişimin korunması, son onay mesajının aynı aktörce ve izinli bağlamda geldiğini kanıtlamaz. Bu labda son rol atama adımı önceki ekranların yetki kontrolünden geçtiğini varsayar. Karar serverın doğruladığı bir işlem bağlamı yerine istemcinin adım sırası iddiasına bırakılır. Hassas sonuç kullanıcı rolünün değişmesidir; sadece onay sayfasının açılması değildir.

## Kamu çözümünün açıklamalı akışı

1. Kamu çözümü yönetici akışından rol atamanın onay adımını ayırır. Bu normal referans, hangi mesajın kalıcı değişikliği yaptığını anlamaya yarar; yöneticiye verilen başlangıç yetkisi bir keşif sonucu değildir.
2. Kaynak normal principalın bu son adımda ayrıca denetlenmediğini açıklar. Son mesajı alan backendin önceki sayfalara erişimi otomatik doğru sayması, workflow ile authorization arasında kopukluk yaratır.
3. Labın bitişi normal eğitim hesabının yönetici olmasıdır. Bu not istemci mesajını yeniden kullanma tarifi içermez; aktör, hedef hesap, pending işlem bağlamı ve commit kararının neden birlikte doğrulanması gerektiğini anlatır.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Aktörün oturumu, hedef nesnenin sahibi, istenen işlem ve işleme ait yetki kararı ayrı kaydedilir. Aşağıdaki kontroller açıklama amaçlı test tasarımıdır; bu görevde uygulanmadı.

**Pozitif kontrol:** İzinli yönetici doğru hedef için normal onaylı rol değişimini tamamlar; bu referans sürecin olağan durum geçişlerini tanımlar.

**Negatif kontrol:** Normal hesap doğrudan son adıma ulaşsa veya başka aktörün başlattığı işlem bağlamını sunsa bile rol atama reddedilmelidir. Onay ekranına erişimin reddi tek başına son işlemi korumaz.

## Yanlış pozitif ve alternatif açıklamalar

Onay sayfasının gelmesi ya da genel başarı metni kalıcı rol değişimi değildir. Önceden yükseltilmiş hesap, paylaşılan session ve başka hedef kullanıcının değişimi yanlış yorum yaratabilir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Her adımda ve özellikle commit noktasında güncel actor yetkisini kontrol et. Server tarafındaki pending işlemi aktör, hedef ve izinli değişikliğe bağla; geçerlilik süresi ve tekrar kullanım kuralını tanımla. İstemci onay bayrağını tek yetki kanıtı sayma.

## Yeniden test sınırı

Normal izinli kullanım korunurken bu labın negatif kontrolündeki aktör/nesne/işlem birleşimi reddedilmelidir. Hem yanıt verisi hem kalıcı iş sonucu kontrol edilir; burada yeniden test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

İlk ekran normal kullanıcıya kapalıysa son onay eyleminin ayrıca yetki denetimine neden ihtiyacı vardır?

HTTP mesajları yalnız kullanıcı arayüzünün sırayla ilerlemesiyle oluşmaz. Son adım kendi aktörünü, hedefini ve serverdaki işlem durumunu doğrulamazsa önceki ekran kontrolü bu isteğe taşınmış sayılmaz. Her commit bağımsız politika kararı gerektirir.

## Tamamlanma ve araç koşulu

Resmî kartın hedefi verilen yönetici örneğindeki çok adımlı rol atama sürecini incelemek ve normal eğitim hesabını yönetici rolüne yükseltmektir. İş akışı veya rol değişikliği çalıştırılmadı.

Kamu çözümünde tarayıcı ve bazı lablarda Burp ile gözlem anlatılır. Bu not araç komutu veya gönderilecek istek üretmez; canlı lab, login, launch, interception, hesap veya veri işlemi yapılmadı.

İlgili dersler: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu lab kartı ve Solution gövdesi değerler redakte edilerek sonuna kadar okundu. Akış özgün Türkçe mekanizma açıklamasıdır; endpoint, payload, kullanıcı, parola, token veya oturum değeri aktarılmaz. Bağlı community medya yalnız listelendi, açılmadı. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/access-control/lab-multi-step-process-with-no-access-control-on-one-step)
