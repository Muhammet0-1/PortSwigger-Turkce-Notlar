---
id: ps-s0e8677dfdcf8
title: PHP Wakeup Property Erişimi ve Callback Zinciri Çözümü
tur: kaynak açıklaması
seviye: expert
on_kosullar:
- A21-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-developing-a-custom-gadget-chain-for-php-deserialization
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A21-04](../academy/ps-a21-04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# PHP Wakeup Property Erişimi ve Callback Zinciri Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-developing-a-custom-gadget-chain-for-php-deserialization) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

CustomTemplate.__wakeup Product kurar; Product alan okumaya çalışırken DefaultMap üzerinde olmayan property __get metodunu tetikler. Bu yöntem callback seçimini call_user_func sinkine taşır.

## Kamu çözümünün açıklamalı akışı

1. Kaynak çözüm erişilebilir sınıf yedeğinden wakeup, Product ve DefaultMap yöntemlerini birlikte okur.
2. Her kenarda taşınan alanı kaydet: default_desc_type istenen property adını, desc hedef nesneyi, callback çağrılacak fonksiyonu belirler.
3. Beklenmeyen property erişiminin __get çağrısını tetiklemesiyle saldırgan verisi fonksiyon argümanına dönüşür; serialization ve taşıma uzunlukları tutarlı kalır.
4. Kaynak çözüm tehlikeli callback ile dosya etkisine ulaşır; bu belgede callback çağrısı veya komut yürütme yoktur.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal desc nesnesinde beklenen property okuması baseline’dır. Aynı girdide property mevcutsa veya callback sabit etkisiz işleve bağlıysa aynı zincir etkisi oluşmamalıdır.

## Yanlış pozitif ve alternatif açıklamalar

__get metodunun bulunması yeterli değildir; gerçekten olmayan alan erişimi ve callback kontrolü gerekir. Hata mesajı çağrının tamamlandığını kanıtlamaz.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Dış nesne grafiğini kabul etme; callbackleri sabit dar listeye bağla; magic method içinde hassas yan etkileri kaldır.

## Yeniden test sınırı

Normal işlev korunurken bu nottaki kaynak akışının güven sınırında kesildiğini ve ikinci sink varsa onun da güvenli kaldığını ayrı kanıtla. Burada gerçek regresyon çalıştırılmadı.

## Alıştırmanın gerekçeli cevabı

Zincirin örtük kenarı hangisidir?

Olmayan property okuması __get metoduna dönüşür; bu dil davranışı veri akışında açıkça gösterilmezse sink bağı anlaşılmaz.

## Tamamlanma ve araç koşulu

Resmî kartın hedefi özel gadget zinciri üzerinden kod yürütme sağlayıp belirtilen eğitim dosyasını silmektir. Burada kod yürütülmedi veya dosya silinmedi.

Burp Inspector/Decoder ve Repeater kaynak yöntemidir; araç çalıştırılmadı.

İlgili dersler: [A21-04 - Gadget Zincirinde Kaynak Kanca ve Sink Bağı](../academy/ps-a21-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Resmî kamu lab açıklaması ve Solution okundu; bağlı dış araç ve medya içerikleri ayrıca incelenmedi. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-developing-a-custom-gadget-chain-for-php-deserialization)
