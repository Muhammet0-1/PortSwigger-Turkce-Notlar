---
id: ps-sc69ca19f08fd
title: Zaman Duyarlı Reset Tokenında Eşitlik ile Nedeni Ayırmak Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A09-02
- A09-03
- A09-04
kaynaklar:
- https://portswigger.net/web-security/race-conditions/lab-race-conditions-exploiting-time-sensitive-vulnerabilities
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A09-02](../academy/ps-a09-02.md), [A09-03](../academy/ps-a09-03.md), [A09-04](../academy/ps-a09-04.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab yok  

# Zaman Duyarlı Reset Tokenında Eşitlik ile Nedeni Ayırmak Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/race-conditions/lab-race-conditions-exploiting-time-sensitive-vulnerabilities) bu anlatımın kaynağıdır. **PRACTITIONER** seviyesindeki labın HTML çözümü okundu; canlı lab çalıştırılmadı. İngilizce başlık alias olarak korundu. Bu not beklentiyi öğretir, kullanıcının başarı kaydı değildir.

## Mekanizma ve korunacak ilişki

Aynı veya ilişkili üretim girdisinden hesaplar arasında tekrar eden tokenlar, reset talebiyle kimlik bağının yetersizliğiyle birleşebilir. Kaynak timestamp temelli açıklama verir. Salt dış gözlem, cache, tekrar kullanım, sayaç veya başka deterministik girdileri elemeden timestampin zorunlu neden olduğunu göstermez.

## Kamu çözümünün açıklamalı akışı

1. Kaynak kendi lab hesabının reset e-postasındaki kullanıcı adı ve token alanlarını inceler. Ardışık farklı tokenlar yalnız örneklerin farklı olduğunu gösterir; CSPRNG kullanıldığının kanıtı değildir.

2. Aynı session ile paralel gönderimde yanıtlar arasında gecikme görülür. Kaynak yeni bir session ve ona ait CSRF bağını kullanarak karşılaştırır. Cookie adından PHP tahmini bir ipucudur; handler/locking mekanizmasının kesin tespiti değildir.

3. Kaynak daha yakın zamanlı işlemlerde eşit tokenlar gözlediğini söyler. Bu korelasyonun ardından iki farklı lab kullanıcısının reset ilişkisini sınar; tek başına token biçiminden doğrudan hesaba geçiş sonucu çıkarmamıştır.

4. Kaynak kontrol edilen lab e-postasındaki reset bağlantısını diğer kullanıcı bağlamında değerlendirir, reset formu kabulünü ve sonraki girişi kontrol eder; son koşul belirtilen kullanıcı silme işlemidir. Bu çalışma reset istemedi, e-posta okumadı veya hesap değiştirmedi.

## Pozitif kontrol ret kontrolü ve alternatifler

Kullanıcı/amaç/talep revizyonu bağları ve tek kullanım kontrolü ayrı kaydedilir. Yanıt sürelerinin yakınlığı üretim anlarının eşitliğini ölçmez; aynı token iki bağımsız kayıtla karıştırılmamalıdır. A09-03 varsayılan files session handler ile custom handler ayrımını açıklar. PHP CLI burada bulunmadığı için kilit veya token deneyi yapılmadı.

Başarısız deneme kaydını silerek yalnız başarılı sinyali seçme. Normal izinli akışın çalışması ve normal ret koşulunun reddedilmesi birlikte önemlidir. Her şeyi reddeden bir sistemde ihlal görünmemesi, doğru iş davranışını doğrulamaz. Bu notta yeni gözlem üretilemediği için açıklama kaynak beklentisi seviyesindedir.

## Düzeltme ve tekrar sınama

Token üretiminde uygun CSPRNG ve yeterli entropi kullan; ayrıca kullanıcı, amaç, talep, süre ve tüketim durumunu doğrula. Timestampi hashlemek entropi eklemez. Reset kaydının tüketimi atomik olmalı; güvenli rastgelelik tek başına replay, yanlış kullanıcı bağı veya süreçler arası yarışları çözmez.

Düzeltme sonrasında aynı iş invariantı sınanır; farklı bir başarı mesajı görmek tek başına yeterli değildir. Mevcut AP06'nın 14 testi tek süreç/bellek modeline aittir. Veritabanı, PHP session, kriptografi, HTTP veya bu labın tamamlanması için yeni sonuç sayılmaz.

## Alıştırmanın gerekçeli cevabı

Kesin gözlem, kaydedilen iki tokenın eşitliği ve ölçülen yanıt süreleridir. Timestamp girdisi, üretim anının eşitliği ve başka kullanıcı için kabul edilme ayrı hipotezlerdir. Kaynağın kesin dilini daha geniş bir uygulama garantisi olarak taşımamak gerekir.

## Tamamlanma ve araç koşulu

Kaynak bu labı paylaşılan durum yarışı içermeyen, hassas zamanlamayla görünür olan bir token üretim kusuru olarak tanımlar. Tamamlanma belirtilen hedef hesabın reset akışı, o hesaba giriş ve admin panelinde belirtilen kullanıcı silme koşuludur. İki tokenın eşitliği tek başına üretim algoritmasını ispatlamaz.

Kaynak lab Burp Suite 2023.9 veya üstünü belirtir. Bu kaynak alt sınırıdır; kullanıcının kurulu sürümü/editionı gözlenmedi. Repeater grubu Community ve Professional belgelerinde bulunur; Professional custom action ayrı kolaylıktır.

İlgili dersler: [A09-02 - Yarış Hipotezini Başlangıç Ölçümü ve Kanıtla Sınamak](../academy/ps-a09-02.md) · [A09-03 - Uç Nokta Sayısı Session Kilidi ve Ara Nesne Durumunu Ayırmak](../academy/ps-a09-03.md) · [A09-04 - Zaman Duyarlı Token ve Atomik Önleme Sınırlarını Kurmak](../academy/ps-a09-04.md)

**Durum:** Kaynak temelli çözüm hazırlandı. Canlı lab, satın alma, parola denemesi, e-posta/hesap işlemi, kullanıcı silme veya yük otomasyonu yapılmadı. Kullanıcının öğrenmesi ve Academy hesabı bilinmiyor. Gerçek credential/token/cookie saklanmadı. Bağlantılı medya bu okuma kapsamında değil.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/race-conditions/lab-race-conditions-exploiting-time-sensitive-vulnerabilities)
