---
id: ps-s38baa7bec6b5
title: Tahmin Edilemez Yönetim Adresinin Yetki Kontrolü Yerine Kullanılması Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Tahmin Edilemez Yönetim Adresinin Yetki Kontrolü Yerine Kullanılması Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Tahmin edilemez yol, kimlik ve yetki denetiminin yerine konmuştur. Kamu çözümü istemciye gönderilen JavaScriptte yönetim adresinin bulunabildiğini anlatır. İstemcinin okuyabildiği kaynak içinde saklanan konum, serverın yalnız yöneticilere güvenle verebileceği bir yetki belgesi değildir. Konum ifşası ile işlevin yetkisiz kabulü birlikte vardır; yalnız adresin yayımlanması tek başına erişim kontrolü kusurunun tamamı değildir.

## Kamu çözümünün açıklamalı akışı

1. Kaynak açıklaması görünür sayfa ile tarayıcıya teslim edilen kaynak metni ayırır. Arayüzde gösterilmeyen bir yönlendirme bilgisi yine istemciye gönderilmiş olabilir; görünmezlik gizlilik garantisi değildir.
2. İstemci kaynak metnindeki yönetim konumu keşif aşamasını tamamlar. Bundan sonra sorulan soru adresin karmaşıklığı değil, bu işlevin çağıran aktörü hangi server kuralıyla yetkilendirdiğidir.
3. Kamu çözümü panel işlevinin belirtilen kullanıcıyı silmeye izin vermesiyle labı bitirir. Savunma bakımından adresi yeniden rastgeleleştirmek yalnız ilk keşif maliyetini değiştirir; işlem politikası yine eksiktir.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Aktörün oturumu, hedef nesnenin sahibi, istenen işlem ve işleme ait yetki kararı ayrı kaydedilir. Aşağıdaki kontroller açıklama amaçlı test tasarımıdır; bu görevde uygulanmadı.

**Pozitif kontrol:** Normal public içerik kaynak metniyle birlikte ziyaretçiye sunulur; yetkili yöneticinin panel kullanımının korunması işlev kontrolüdür.

**Negatif kontrol:** Ayrıcalıksız aktör yönetim adresini biliyor olsa bile panel verisi ve silme işlemi reddedilmelidir. Bilinmeyen yolun bulunamaması bu yetki kontrolünü sınamaz.

## Yanlış pozitif ve alternatif açıklamalar

JavaScriptte bir yönetim URLsi bulunması işlevin korumasız olduğunu kanıtlamaz; kullanılmayan eski adres veya yalnız statik link olabilir. Son işlem yetkisi ayrıca değerlendirilir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Yönetim izinlerini güvenilir server principalı ve operasyon politikasıyla bağla. Gereksiz iç yönlendirme bilgisini azaltmak yardımcıdır; doğru yetkilendirme konum açığa çıktığında da çalışmalıdır.

## Yeniden test sınırı

Normal izinli kullanım korunurken bu labın negatif kontrolündeki aktör/nesne/işlem birleşimi reddedilmelidir. Hem yanıt verisi hem kalıcı iş sonucu kontrol edilir; burada yeniden test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

Yönetim adresi her dağıtımda değişiyor ama server rol denetlemiyorsa güven sınırı neden hâlâ eksiktir?

Rastgele adres keşfi zorlaştırır, çağıranın yetkisini doğrulamaz. Konum istemci kaynağı, log veya başka ilişkiyle öğrenildiğinde işlev yine korunmasız kalır. Yetki kararı adresin gizli kalmasına bağlı olmamalıdır.

## Tamamlanma ve araç koşulu

Resmî kartın hedefi uygulamada bir yerde açıklanan yönetim konumunu bulup panele erişmek ve belirtilen eğitim kullanıcısını silmektir. Konum araması veya hesap işlemi yapılmadı.

Kamu çözümünde tarayıcı ve bazı lablarda Burp ile gözlem anlatılır. Bu not araç komutu veya gönderilecek istek üretmez; canlı lab, login, launch, interception, hesap veya veri işlemi yapılmadı.

İlgili dersler: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu lab kartı ve Solution gövdesi değerler redakte edilerek sonuna kadar okundu. Akış özgün Türkçe mekanizma açıklamasıdır; endpoint, payload, kullanıcı, parola, token veya oturum değeri aktarılmaz. Bağlı community medya yalnız listelendi, açılmadı. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url)
