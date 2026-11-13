---
id: ps-s0ad84cf1821e
title: Inherited Yetki Alanının Yönetim Kararına Taşınması Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A28-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/prototype-pollution/server-side/lab-privilege-escalation-via-server-side-prototype-pollution
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A28-04](../academy/ps-a28-04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Inherited Yetki Alanının Yönetim Kararına Taşınması Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/prototype-pollution/server-side/lab-privilege-escalation-via-server-side-prototype-pollution) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Adres güncellemesinin güvensiz JSON merge yolu prototypeı etkiler; yanıtta inherited alanlar görünür. Own olmayan isAdmin kararı mirastan değişir ve yönetim yetkisine taşınır.

## Kamu çözümünün açıklamalı akışı

1. Kaynak adres formunun JSON update isteği ve güncellenmiş kullanıcı nesnesi yanıtıyla başlangıç davranışını belirler.
2. Markerın üst düzey kullanıcı yanıtında görünmesi inherited alanların dolaşıldığı hipotezini destekler; yalnız echo olasılığı ayrıca düşünülür.
3. Yetkiyle ilişkili alanın mirastan etkilenmesi, panel görünürlüğü ve yönetim işlemi kaynakta ayrı son aşamalar olarak gösterilir. Belirtilen silme yalnız resmî tamamlanma koşulu olarak aktarılır.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Temiz başlangıç bağlamı, normal işlev ve tek değişkenli girdi karşılaştırması ayrı kaydedilir. Source değişimi, tüketici okuması ve son etki birbirine karıştırılmaz.

**Pozitif kontrol:** Kaynak kartındaki normal giriş ve işlevin izinli biçimde çalışması baseline olur; mevcut kullanıcı oturumu ve süreç durumu aynı kayıtta tutulur.

**Negatif kontrol:** Normal kullanıcı aynı yönetim işlemine erişmemelidir. Yalnız yanıtta role benzer alanın veya panel linkinin değişmesi, serverdaki son işlem iznini kanıtlamaz.

## Yanlış pozitif ve alternatif açıklamalar

Doğrudan echo, own alan kopyalama, önceki denemeden kalan durum veya araç sinyali son güvenlik etkisi gibi sunulmamalıdır. Bu labın aşağıdaki özgül karşılaştırması esas alınır.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Adres şemasını izinli own alanlarla sınırla; authorizationı kullanıcı kontrollü config mirasından kurma ve her yönetim işleminde güvenilir server kaydına göre kontrol et.

## Yeniden test sınırı

Normal işlev korunurken bu labın source yolu ve gadget tüketimi ayrı negatif kontrollerle engellenmeli. Yeni temiz bağlamda ve aynı aktörle karşılaştırma yapılır; burada test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

Kullanıcı verisi güncelleme yetkisi, principalın yönetici yetkisini değiştirme yetkisi değildir. Miras okuması bu sınırı yanlışlıkla birleştirir.

## Tamamlanma ve araç koşulu

Kart verilen normal hesapla sunucu sourceu ve yetki gadgetını belirleyip yönetim panelinde belirtilen eğitim kullanıcısını silmeyi ister. Hesapla giriş veya veri değiştirme yapılmadı.

Kaynak Proxy history, Repeater ve tarayıcı yönetim paneli kullanır; burada oturum, HTTP isteği veya hesap silme yok.

İlgili dersler: [A28-04 - Sunucu Prototype Pollution İçin Yansımalı ve Davranışsal Kanıt](../academy/ps-a28-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Solution ve sunucu kalıcılığı/restart Note bölümü tam okundu; credential kopyalanmadı. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (4) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/prototype-pollution/server-side/lab-privilege-escalation-via-server-side-prototype-pollution)
