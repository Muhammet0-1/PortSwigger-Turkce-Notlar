---
id: ps-s846c1ddd4b04
title: Yerel Sunucu Güvenini İkinci İstek Yetkisinden Ayırmak Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A10-01
- A10-02
kaynaklar:
- https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab/ağ isteği yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A10-01](../academy/ps-a10-01.md), [A10-02](../academy/ps-a10-02.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab/ağ isteği yok  

# Yerel Sunucu Güvenini İkinci İstek Yetkisinden Ayırmak Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost) bu açıklamanın kaynağıdır. **APPRENTICE** seviyesindeki labın HTML açıklaması, varsa Note ve Solution gövdesi okundu; canlı lab başlatılmadı. İngilizce başlık alias olarak korundu. Kaynaktaki kesin adres, kullanıcı, payload ve OAST alanı kasaya alınmadı.

## Mekanizma ve korunacak ilişki

Kaynak senaryosunda kullanıcı yönetim arayüzüne doğrudan erişemezken stok fetcher'ı sunucu içinden aynı arayüze ulaşır. Yönetim bileşeni bağlantının yerel olmasını yetki gibi yorumladığında, dış kullanıcının seçtiği hedef ikinci isteğin daha geniş güvenini devralır. Açık yalnız URL alma değildir; yerellik güveni ve durum değiştiren yönetim işleminin birleşimidir.

## Kamu çözümünün açıklamalı akışı

1. Kamu çözümü doğrudan yönetim yolunun erişilemediğini baseline olarak gözlemler.

2. Normal ürün stok isteği Burp ile yakalanır ve Repeater'a gönderilir; URL alanının sunucu tarafında fetch edildiği doğrulanır.

3. Kaynak, bu alanı labın yerel yönetim hedefiyle değiştirince yönetim içeriğinin ön uç cevabında görünmesini bekler.

4. Yönetim HTML'sindeki lab işlem yolu kullanılarak atanmış test kullanıcısı silinir. Bu kasa kesin adresi/kullanıcıyı saklamadı ve işlemi çalıştırmadı.

Akış kaynak mekanizmasını öğretir; çalıştırılmış bir exploit, scan, callback veya kullanıcı işlemi değildir. Tam payload, hedef aralığı ve otomasyon ayarı kopyalanmaz.

## Pozitif kontrol ret kontrolü ve alternatifler

Pozitif kontrol normal stok sorgusunun çalışmasıdır. Ret kontrolleri; kayıtlı olmayan hedef, yönetim yolu ve durum değiştiren yöntem/işlem için ayrı olmalıdır. Doğrudan erişim reddi ile fetcher üzerinden içerik dönüşü aynı oturum/iş koşulunda karşılaştırılır. Yönetim sayfasını görmek, kullanıcının silindiğini tek başına kanıtlamaz; kaynak tamamlanma durumu ayrı kalıcı etki kaydıdır.

Yalnız farklı status satırını veya OAST callback'i seçmek kanıtı bozar. Normal işlev, yasak hedefin reddi, ret sonrasında worker/sonuç oluşmaması ve labın gerçek tamamlanma koşulu ayrı kaydedilir. Ağ veya parser hatası, hedef yetkisini otomatik kanıtlamaz.

## Düzeltme ve tekrar sınama

Serbest URL yerine sunucunun yönettiği stok-servis anahtarı kullan; scheme/host/port/yolu güvenilir kayıttan üret; fetcher'ın iç yönetim ağına çıkışını kapat. Yönetim arayüzü, yerel kaynak varsayımı yerine güçlü servis kimliği ve işlem/nesne authorization uygulasın. Durum değiştiren işlemler ayrıca CSRF/yeniden doğrulama gibi bağlama uygun korumalara sahip olmalıdır.

Düzeltme aynı iş invariantını normal ve ret kontrolleriyle korumalıdır. Her şeyi engellemek işlevsel başarı değildir. Yerel kâğıt modelleri gerçek resolver, proxy, HTTP istemcisi, Burp veya Academy labı sonucuna dönüşmez.

## Alıştırmanın gerekçeli cevabı

Tablo en az `gelen kullanıcı`, `istenen iş`, `fetcher servis kimliği`, `bağlantı hedefi`, `yönetim işlemi`, `hedef nesne` ve `karar` sütunlarını taşır. Yerel ağ kaynağı kimlik değildir. Kullanıcının stok sorgusu izni, fetcher'ın yönetim silme yetkisine dönüşmez; yönetim servisi de her çağrıda işlemi ve nesneyi doğrular.

## Tamamlanma ve araç koşulu

Kamu labı, stok kontrolü yapan sunucu bileşeninin kendi yerel yönetim arayüzüne kullanıcı adına istek gönderebilmesini öğretir. Kaynak tamamlanma koşulu, labın belirlediği yönetim işlemiyle atanmış test kullanıcısını silmektir; gerçek kullanıcı adı, adres veya işlem bu kasada saklanmaz ve canlı eylem yapılmaz.

Kaynak Repeater kullanır; sayfa belirli edition veya minimum sürüm söylemez. Kurulu sürüm/edition bilinmiyor.

İlgili dersler: [A10-01 - Sunucu İsteğinde Aktör Hedef ve Yetki Sınırlarını Ayırmak](../academy/ps-a10-01.md) · [A10-02 - URL Kararını Parser Redirect ve DNS Adımlarına Bağlamak](../academy/ps-a10-02.md)

## Araç medya ve okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Lab başlatma, login, hedef taraması, iç adres isteği, Collaborator, payload, kullanıcı silme veya DNS/HTTP otomasyonu yapılmadı. Kullanıcının öğrenmesi ve Academy hesabı bilinmiyor. 3 community video keşfedildi ama izlenmedi; promosyon başlığı öğretim kanıtı sayılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost)
