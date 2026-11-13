---
id: ps-s761e0c689dec
title: Gizlenen Yönetim Yolunda Sunucu Yetki Kontrolünün Eksikliği Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality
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

# Gizlenen Yönetim Yolunda Sunucu Yetki Kontrolünün Eksikliği Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Bu labda aktör ayrıcalıklı bir kimlik kanıtı sunmadan yönetim işlevine ulaşabilir. Yönetim yolunun normal arayüzde görünmemesi, sunucunun o işlem için izin denetimi yaptığı anlamına gelmez. Kamu çözümünde robotlara yönelik keşif metni yolun yerini açıklar; bu metin erişim politikasını uygulamaz. Eksik sınır, hassas işlevi çağıran principal ile kullanıcı silme yetkisinin eşleştirilmesidir.

## Kamu çözümünün açıklamalı akışı

1. Kaynak açıklaması önce yönetim yolunun herkese okunabilen bir keşif belgesinde yer aldığını gösterir. Bu aşama yalnız işlevin konumunun öğrenilmesidir; yetkinin elde edildiği anlamına gelmez.
2. Sonraki kaynak gözlemi, yönetim arayüzünün ek bir yetki kararı olmadan sunulmasıdır. Panelin okunması ile paneldeki durum değiştiren işlemin kabulü ayrı güvenlik iddialarıdır; aynı başlık altında toplanmamalıdır.
3. Resmî bitiş kullanıcının silinmesidir. Kaynak bu işlevin de korunmadığını örnekler; bu not yalnız açıklamayı aktarır. Yolun gizlenmesi keşfi zorlaştırsa bile eksik server authorization kararını tamamlamaz.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Aktörün oturumu, hedef nesnenin sahibi, istenen işlem ve işleme ait yetki kararı ayrı kaydedilir. Aşağıdaki kontroller açıklama amaçlı test tasarımıdır; bu görevde uygulanmadı.

**Pozitif kontrol:** Uygulamanın normal public sayfası amaçlanan ziyaretçiye açık kalır; izinli yönetici için yönetim işlevi ayrı normal kullanım örneğidir. Bu iki rol birbirine eşitlenmez.

**Negatif kontrol:** Ayrıcalığı olmayan aktör hem yönetim verisini okumada hem kullanıcı silme eyleminde reddedilmelidir. Menü bağlantısının kaldırılması bu negatif kontrolün yerine geçmez.

## Yanlış pozitif ve alternatif açıklamalar

Panel yolunu görmek veya yönetim başlıklı bir sayfa almak tek başına kullanıcı silme yetkisi göstermez. Eski yönetici oturumu ya da statik panel taslağı görünümü yanlış sonuç yaratabilir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Yönetim route ve service işlemlerinde server tarafından doğrulanan kimlik/rol politikası uygula. Varsayılan ret kullan; yalnız arayüzde bağlantıyı kaldırmaya veya robot yönergesine güvenme. Her hassas işlem için yetkiyi yeniden değerlendir.

## Yeniden test sınırı

Normal izinli kullanım korunurken bu labın negatif kontrolündeki aktör/nesne/işlem birleşimi reddedilmelidir. Hem yanıt verisi hem kalıcı iş sonucu kontrol edilir; burada yeniden test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

Bir yönetim sayfasının adresini bilmek ile o sayfanın hassas işlemini yapabilmek hangi iki ayrı kanıt ister?

Adresin bulunması keşif kanıtıdır; ayrıcalıksız principal altında korunan işlemin kabulü yetkilendirme hatası kanıtıdır. Adres sır olmaktan çıktığında da güvenli uygulama aynı işlemi reddetmelidir. Bu nedenle savunma adresi değiştirmeye indirgenemez.

## Tamamlanma ve araç koşulu

Resmî kartın hedefi korumasız yönetim işlevine erişip belirtilen eğitim kullanıcısını silmektir. Burada panele erişilmedi veya kullanıcı silinmedi.

Kamu çözümünde tarayıcı ve bazı lablarda Burp ile gözlem anlatılır. Bu not araç komutu veya gönderilecek istek üretmez; canlı lab, login, launch, interception, hesap veya veri işlemi yapılmadı.

İlgili dersler: [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu lab kartı ve Solution gövdesi değerler redakte edilerek sonuna kadar okundu. Akış özgün Türkçe mekanizma açıklamasıdır; endpoint, payload, kullanıcı, parola, token veya oturum değeri aktarılmaz. Bağlı community medya yalnız listelendi, açılmadı. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality)
