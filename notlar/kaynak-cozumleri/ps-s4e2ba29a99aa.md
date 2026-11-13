---
id: ps-s4e2ba29a99aa
title: Ön Katman ve Backend Arasında Etkin Yolun Ayrışması Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/access-control/lab-url-based-access-control-can-be-circumvented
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

# Ön Katman ve Backend Arasında Etkin Yolun Ayrışması Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/access-control/lab-url-based-access-control-can-be-circumvented) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Ön katman erişim kararını bir yol gösterimine, backend routing ise frameworkün kabul ettiği başka yol girdisine bağlar. Aynı mesaj için doğrulanan kaynak ile gerçekten işlenen kaynak ayrışır. Kamu kartı backendin yol geçersiz kılma başlığı desteklediğini açıklar; sorun başlık adından ziyade güvenilmeyen istemcinin etkin route kararını değiştirmesidir. Backendde bağımsız işlem yetkisi bulunmadığı için ön katmanın filtresi tek sınır olarak kalmıştır.

## Kamu çözümünün açıklamalı akışı

1. Kaynak ilk ret yanıtının ön katmandan gelebileceğini düşünür; basit yanıt görünümü tek başına kesin mimari kanıt sayılmaz. Sonraki farklı route sonucu hangi bileşenin hangi yol temsilini tükettiğini ayırmak içindir.
2. Kamu çözümü görünür request path ile backendin etkin yolu farklı kaynaklardan aldığını gösterir. Konu yeni bir kullanıcı kimliği üretmek değil, yetkilendirilen nesne ile kullanılan routeun aynı olmamasıdır.
3. Kaynak son yönetim eyleminde path ile parametrelerin farklı mesaj alanlarında taşınabildiğini ayrıca gösterir. Panel görüntüsü ve belirtilen kullanıcıyı silme ayrı tamamlanma basamaklarıdır; burada header değeri veya istek tarifi üretilmedi.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Aktörün oturumu, hedef nesnenin sahibi, istenen işlem ve işleme ait yetki kararı ayrı kaydedilir. Aşağıdaki kontroller açıklama amaçlı test tasarımıdır; bu görevde uygulanmadı.

**Pozitif kontrol:** Normal public route izinli kullanımını korur; yetkili yönetici için doğru yönetim yolu bağımsız doğrulanmış kimlikle çalışır.

**Negatif kontrol:** Çelişen yol gösterimleri olduğunda mesaj reddedilmeli veya bütün katmanlar aynı doğrulanmış etkin yolu kullanmalıdır. Normal ziyaretçi alternatif routing girdisiyle yönetim eylemi yapamamalıdır.

## Yanlış pozitif ve alternatif açıklamalar

Genel bulunamadı yanıtı tek başına backend route denetimini veya yönetim yetkisini kanıtlamaz. Ret sayfasının sadeliği de proxy katmanına ilişkin yalnız hipotezdir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Public girişte güvenilmeyen override alanlarını kaldır; proxy ile backend arasında açık ve tek bir canonical path sözleşmesi kur. Yetkilendirmeyi gerçek controller/service operasyonunda da uygula; gateway URL filtresini tek savunma sayma.

## Yeniden test sınırı

Normal izinli kullanım korunurken bu labın negatif kontrolündeki aktör/nesne/işlem birleşimi reddedilmelidir. Hem yanıt verisi hem kalıcı iş sonucu kontrol edilir; burada yeniden test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

Bir katmanın doğruladığı URL ile başka katmanın kullandığı route farklıysa doğru görünen bir filtre neden yetersiz kalır?

Filtre kendi girdisine göre doğru karar verse bile hassas işlem başka kaynak tarafından seçiliyorsa karar o işlemi kapsamamıştır. Güvenlik politikası normalize edilmiş etkin hedef ve gerçek operasyon üzerine uygulanmalıdır.

## Tamamlanma ve araç koşulu

Resmî kartın hedefi ön katmanın URL engeline rağmen yönetim paneline erişmek ve belirtilen eğitim kullanıcısını silmektir. Yönetim isteği veya hesap işlemi yapılmadı.

Kamu çözümünde tarayıcı ve bazı lablarda Burp ile gözlem anlatılır. Bu not araç komutu veya gönderilecek istek üretmez; canlı lab, login, launch, interception, hesap veya veri işlemi yapılmadı.

İlgili dersler: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu lab kartı ve Solution gövdesi değerler redakte edilerek sonuna kadar okundu. Akış özgün Türkçe mekanizma açıklamasıdır; endpoint, payload, kullanıcı, parola, token veya oturum değeri aktarılmaz. Bağlı community medya yalnız listelendi, açılmadı. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/access-control/lab-url-based-access-control-can-be-circumvented)
