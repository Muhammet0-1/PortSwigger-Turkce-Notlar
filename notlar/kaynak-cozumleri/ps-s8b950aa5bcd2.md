---
id: ps-s8b950aa5bcd2
title: Dış Kütüphane Gadgetı ve Kurban Bağlamının Ayrılması Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A28-02
- PF10
kaynaklar:
- https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-client-side-prototype-pollution-in-third-party-libraries
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A28-02](../academy/ps-a28-02.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Dış Kütüphane Gadgetı ve Kurban Bağlamının Ayrılması Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-client-side-prototype-pollution-in-third-party-libraries) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

URL fragmentinden gelen prototype alanı minified dış kütüphanedeki hitCallback üzerinden string kabul eden setTimeout sinkine ulaşır. Kendi tarayıcındaki PoC ile victim delivery ayrı aşamalardır.

## Kamu çözümünün açıklamalı akışı

1. Kaynak DOM Invaderın hash yani fragment içinde iki source gösterdiğini bildirir; bu girdinin HTTP request targetına taşınması gerekmez.
2. Gadget taraması hitCallback okumasını timer sinkine bağlar. Otomatik alert sonucu kendi bağlamındaki zinciri gösterir.
3. Kaynak aracı devreden çıkarıp eğitim exploit serverındaki yönlendirmeyi ve kurban teslimini ayrı son aşama yapar; kartın cookie gösterimi şartı basit alertten farklıdır. Burada yönlendirme belgesi veya cookie üretilmedi.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Temiz başlangıç bağlamı, normal işlev ve tek değişkenli girdi karşılaştırması ayrı kaydedilir. Source değişimi, tüketici okuması ve son etki birbirine karıştırılmaz.

**Pozitif kontrol:** Kaynak kartındaki normal giriş ve işlevin izinli biçimde çalışması baseline olur; mevcut kullanıcı oturumu ve süreç durumu aynı kayıtta tutulur.

**Negatif kontrol:** Kendi tarayıcında basit alert gözlemi, kurbanın belge bağlamındaki kart koşulunu sağlamaz. Fragmentin server logunda yokluğu source için negatif kanıt değildir.

## Yanlış pozitif ve alternatif açıklamalar

Doğrudan echo, own alan kopyalama, önceki denemeden kalan durum veya araç sinyali son güvenlik etkisi gibi sunulmamalıdır. Bu labın aşağıdaki özgül karşılaştırması esas alınır.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Güvenli parser ve dependency güncellemesiyle sourceu kapat; dış kütüphaneye verilen callbackleri kod metni yerine kontrollü fonksiyon sözleşmesiyle sınırla.

## Yeniden test sınırı

Normal işlev korunurken bu labın source yolu ve gadget tüketimi ayrı negatif kontrollerle engellenmeli. Yeni temiz bağlamda ve aynı aktörle karşılaştırma yapılır; burada test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

Bağımlılık gadgetı sourceun sahipliğini değiştirmez; zincirin aktör ve teslim koşulu ayrıca tamamlanmalıdır.

## Tamamlanma ve araç koşulu

Kart DOM Invader ile source ve DOM XSS gadgetı bulunmasını, sağlanan exploit server üzerinden kurban tarayıcısında document.cookie içeriğini alert ile göstermeyi ister. Gerçek cookie alınmadı, teslim veya lab işlemi yapılmadı.

Kaynak DOM Invader ve exploit server akışı anlatır; burada extension, payload hosting, victim teslimi veya cookie görüntüleme yapılmadı.

İlgili dersler: [A28-02 - İstemci Prototype Pollution Kaynaklarını ve Gadgetlarını Ayırmak](../academy/ps-a28-02.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu kartı ve Solution tam okundu; bağlı araştırma ve Community videosu bu okuma iddiasına dahil değildir. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/prototype-pollution/client-side/lab-prototype-pollution-client-side-prototype-pollution-in-third-party-libraries)
