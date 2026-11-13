---
id: ps-sf8e6e2cacce5
title: Tamamlanmamış Kayıtta Token Türü ve Görünürlük Sınırı Çözümü
tur: kaynak açıklaması
seviye: expert
on_kosullar:
- A09-02
- A09-03
kaynaklar:
- https://portswigger.net/web-security/race-conditions/lab-race-conditions-partial-construction
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı lab yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A09-02](../academy/ps-a09-02.md), [A09-03](../academy/ps-a09-03.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı lab yok  

# Tamamlanmamış Kayıtta Token Türü ve Görünürlük Sınırı Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/race-conditions/lab-race-conditions-partial-construction) bu anlatımın kaynağıdır. **EXPERT** seviyesindeki labın HTML çözümü okundu; canlı lab çalıştırılmadı. İngilizce başlık alias olarak korundu. Bu not beklentiyi öğretir, kullanıcının başarı kaydı değildir.

## Mekanizma ve korunacak ilişki

Kayıt önce görünür olup token alanı daha sonra yazılıyorsa, okuyucu henüz tamamlanmamış nesne üzerinde karar verebilir. Bunun kusura dönüşmesi için girdi türünün kabulü, iç karşılaştırma kuralı ve görünürlük penceresi birlikte gereklidir. Boş parametre veya array kabulü tek başına doğrulama atlatması değildir.

## Kamu çözümünün açıklamalı akışı

1. Kaynak labın kurumsal alan sınırlamasını ve onay e-postası gereğini inceler. Kamuya servis edilen JavaScriptin form bilgisi, onayın POST ve query token ile ilişkisini gösterir. Bu çalışma o lab JavaScriptini canlı hedefte indirmedi; yalnız kamu Solution metnini okudu.

2. Kaynak eksik, sıradan, boş ve bracket biçimli token girişlerine farklı hata yanıtları gösterir. Bu farklar giriş yollarını ayırır; sonraki bölümde belirtilen PHP semantik sınırı nedeniyle empty array sonucunu kesinleştirmez.

3. Kaynak kayıt ile onayı ardışık/paralel karşılaştırırken her denemede yeni kullanıcı adı gerektiğini açıklar. Aynı ad, zaten-var kod yolunu seçer ve ara nesne oluşturma hipotezini sınamaz.

4. Kaynak Turbo Intruder gate gruplarıyla zamanlamayı denemeye devam eder; çok sayıda onay isteği kullanan örneğin birden fazla pakete bölünebileceğini de belirtir. Burada bu script, yük veya kayıt otomasyonu çalıştırılmadı. Kaynağın son kanıtı yalnız hata farkı değil; başarılı kayıt mesajı, o kullanıcıyla giriş ve belirtilen kullanıcı silme koşuludur.

## Pozitif kontrol ret kontrolü ve alternatifler

Kaynak `token[]=` yanıtındaki Array gösterimini boş array diye yorumlar. Varsayılan PHP-8.4 ayrıştırıcısının seçili resmî kodundan ise değersiz bracket alanının bir boş string öğesi taşıması (`['']`) beklenir; bu yerel runtime çıktısı değildir. Hedef framework/SAPI farklı olabilir. Array metni öğe sayısını, null eşitliğini veya karşılaştırma operatörünü ispatlamaz. A09-03 ve a09-visual-review kaydı ayrımı korur. Kaynağın ilk kısaltılmış HTTP örneğindeki `x-www-form-urlencoded` etiketi, sonraki tam örnekteki standart `application/x-www-form-urlencoded` biçimiyle de karıştırılmamalıdır.

Başarısız deneme kaydını silerek yalnız başarılı sinyali seçme. Normal izinli akışın çalışması ve normal ret koşulunun reddedilmesi birlikte önemlidir. Her şeyi reddeden bir sistemde ihlal görünmemesi, doğru iş davranışını doğrulamaz. Bu notta yeni gözlem üretilemediği için açıklama kaynak beklentisi seviyesindedir.

## Düzeltme ve tekrar sınama

Nesneyi geçerli bütün alanlarıyla oluşturup ondan sonra görünür kıl; alternatif olarak açık pending durumundaki bütün hassas kararları reddet. Token girdisine beklenen skaler tür, doluluk, uzunluk ve biçim sözleşmesi uygula; kayıtlı doğrulama değeri hazır değilse fail closed davran. Oluşturma transactionı ve onay tüketiminin datastore davranışı birlikte sınanmalıdır.

Düzeltme sonrasında aynı iş invariantı sınanır; farklı bir başarı mesajı görmek tek başına yeterli değildir. Mevcut AP06'nın 14 testi tek süreç/bellek modeline aittir. Veritabanı, PHP session, kriptografi, HTTP veya bu labın tamamlanması için yeni sonuç sayılmaz.

## Alıştırmanın gerekçeli cevabı

Arrayin boş olduğunu ve henüz oluşturulmamış tokenla eşleştiğini söyleyemezsin. Bu çıktı en fazla farklı bir tür/mesajlaştırma yoluyla uyumludur. Nesne görünürlüğü, gerçek karşılaştırma ve başarılı onay etkisi ayrı kanıt ister.

## Tamamlanma ve araç koşulu

Kullanıcı kaydının var olması ile doğrulama bilgisinin hazır olması arasındaki ara durumu incele. Resmî tamamlanma, sahip olunmayan lab e-posta adresiyle kaydı tamamlamak, giriş yapmak ve belirtilen kullanıcıyı silmektir. Bir hata mesajındaki Array sözcüğü boş array veya null eşitliği kanıtı değildir.

Kaynak lab Burp Suite 2023.9 veya üstünü belirtir. Bu kaynak alt sınırıdır; kullanıcının kurulu sürümü/editionı gözlenmedi. Repeater grubu Community ve Professional belgelerinde bulunur; Professional custom action ayrı kolaylıktır. Kaynak ayrıca güncel Turbo Intruder ister; bu görevde extension kurulmadı.

İlgili dersler: [A09-02 - Yarış Hipotezini Başlangıç Ölçümü ve Kanıtla Sınamak](../academy/ps-a09-02.md) · [A09-03 - Uç Nokta Sayısı Session Kilidi ve Ara Nesne Durumunu Ayırmak](../academy/ps-a09-03.md)

**Durum:** Kaynak temelli çözüm hazırlandı. Canlı lab, satın alma, parola denemesi, e-posta/hesap işlemi, kullanıcı silme veya yük otomasyonu yapılmadı. Kullanıcının öğrenmesi ve Academy hesabı bilinmiyor. Gerçek credential/token/cookie saklanmadı. Bağlantılı medya bu okuma kapsamında değil.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/race-conditions/lab-race-conditions-partial-construction)
