---
id: ps-sd51cab07e9a4
title: Fork Seçeneklerinden Ayrı Bakım Tetikleyicisine RCE Zinciri Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A28-05
- PF10
kaynaklar:
- https://portswigger.net/web-security/prototype-pollution/server-side/lab-remote-code-execution-via-server-side-prototype-pollution
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A28-05](../academy/ps-a28-05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Fork Seçeneklerinden Ayrı Bakım Tetikleyicisine RCE Zinciri Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/prototype-pollution/server-side/lab-remote-code-execution-via-server-side-prototype-pollution) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Adres JSON mergei üzerinden inherited execArgv, yeni Node child process başlangıç argümanlarına taşınır. Bakım işi ayrı tetikleyicidir; kaynak önce etkileşim, sonra eğitim bitiş etkisini açıklar.

## Kamu çözümünün açıklamalı akışı

1. Kamu çözümü JSON girintisinin ham yanıt farkıyla sourceu destekler; bu henüz komut çalışması değildir.
2. Yönetim bakım işlerinin alt süreç oluşturduğu hipotezi kurulur. execArgv üzerinden başlangıç davranışı değişimi ve bakımın yeniden tetiklenmesi ayrı işlemlerdir.
3. Kaynak dış etkileşim gözlemiyle zinciri değerlendirir, ardından eğitim dosyasının silinmesini son koşul olarak anlatır. Bakımın başarısızlığı tek başına RCE kanıtı sayılmaz ve burada son komut kopyalanmaz.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Temiz başlangıç bağlamı, normal işlev ve tek değişkenli girdi karşılaştırması ayrı kaydedilir. Source değişimi, tüketici okuması ve son etki birbirine karıştırılmaz.

**Pozitif kontrol:** Kaynak kartındaki normal giriş ve işlevin izinli biçimde çalışması baseline olur; mevcut kullanıcı oturumu ve süreç durumu aynı kayıtta tutulur.

**Negatif kontrol:** Yalnız source isteği veya yalnız bakım hatası RCE göstermez. Aynı bakım işi temiz durumdayken baseline, kirlenme sonrası tetikleyiciyle korelasyon ikinci kontroldür.

## Yanlış pozitif ve alternatif açıklamalar

Doğrudan echo, own alan kopyalama, önceki denemeden kalan durum veya araç sinyali son güvenlik etkisi gibi sunulmamalıdır. Bu labın aşağıdaki özgül karşılaştırması esas alınır.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Mergei düzelt; child process seçeneklerini güvenilir own alanlarla kur, gereksiz shell/kod değerlendirme yollarını kaldır ve bakım sürecinin yetkisini sınırla.

## Yeniden test sınırı

Normal işlev korunurken bu labın source yolu ve gadget tüketimi ayrı negatif kontrollerle engellenmeli. Yeni temiz bağlamda ve aynı aktörle karşılaştırma yapılır; burada test yürütülmedi.

## Alıştırmanın gerekçeli cevabı

Zincirin kritik ek koşulu source ile sink arasındaki zaman ve tetikleyici bağıdır. Başlangıçta verilen yönetim yetkisi ayrı bir privilege escalation bulgusu değildir.

## Tamamlanma ve araç koşulu

Kart başlangıçta yönetim yetkisi verilen hesapla source ve komut gadgetını bulmayı, belirtilen eğitim dosyasının silinmesini ister. Açık Hint sinkin yönetici işlevi tetiklenince çağrıldığını söyler. Dosya işlemi veya komut yürütülmedi.

Kaynak Repeater, yönetim bakım düğmesi ve Collaborator kullanır; burada hiçbir dış etkileşim, process veya silme işlemi çalıştırılmadı.

İlgili dersler: [A28-05 - Sunucu Prototype Pollution ile Child Process Sınırını Açıklamak](../academy/ps-a28-05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kart Hint, server kalıcılığı Note ve kamu Solution tam okundu. Kaynakta bulunan silme komutu notlara aktarılmadı. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (4) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/prototype-pollution/server-side/lab-remote-code-execution-via-server-side-prototype-pollution)
