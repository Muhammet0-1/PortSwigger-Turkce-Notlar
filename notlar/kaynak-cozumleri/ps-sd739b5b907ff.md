---
id: ps-sd739b5b907ff
title: PHAR Metadata ile Twig Yorumlama Zinciri Çözümü
tur: kaynak açıklaması
seviye: expert
on_kosullar:
- A21-05
- PF10
kaynaklar:
- https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-using-phar-deserialization-to-deploy-a-custom-gadget-chain
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A21-05](../academy/ps-a21-05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# PHAR Metadata ile Twig Yorumlama Zinciri Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-using-phar-deserialization-to-deploy-a-custom-gadget-chain) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

JPG kabul eden upload, dosya yolunu okuyabilen avatar akışı, tarihsel PHAR metadata yüklemesi ve Twig yorumlama zinciri birleşir. Her bağlantı ayrı önkoşuldur; modern PHP’ye otomatik genellenmez.

## Kamu çözümünün açıklamalı akışı

1. Normal geçerli JPG yükleme ve avatar okuma yolunu baseline olarak incele; bu işlevin dosya parametresini nasıl tükettiğini ayır.
2. Kaynak çözüm Blog ve CustomTemplate yedeklerini okuyup alan ilişkisini ve file_exists yolunu belirler; Twig template sinki ikinci yorumlama katmanıdır.
3. Resmî akış PHAR-JPG birleşiminde metadata nesnesi taşır; avatar okuma parametresi PHAR akışını seçtiğinde eski ortamın yükleme davranışı zinciri başlatır.
4. Twig aşamasının ve resmî dosya son durumunun ayrıca kanıtlanması gerekir. Polyglot, arşiv veya SSTI payloadı oluşturulmadı.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Sıradan geçerli JPG normal avatarı göstermelidir. Metadata nesnesi taşımayan görsel aynı tehlikeli zinciri üretmemelidir; upload kabulü tek başına etki değildir.

## Yanlış pozitif ve alternatif açıklamalar

Dosya yüklenmesi PHAR yorumlandığını göstermez. PHP sürümü, metadata API’si, Twig sürümü ve sınıf bulunabilirliği zinciri kırabilir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Dosya yolunu sunucu kimliğinden çöz; wrapper seçimini client’a bırakma; metadata nesnesini yükleme; template metni ile veriyi ayır; kaynak yedeklerini kaldır.

## Yeniden test sınırı

Normal işlev korunurken bu nottaki kaynak akışının güven sınırında kesildiğini ve ikinci sink varsa onun da güvenli kaldığını ayrı kanıtla. Burada gerçek regresyon çalıştırılmadı.

## Alıştırmanın gerekçeli cevabı

Neden yalnız upload filtresini düzeltmek yeterli olmayabilir?

Upload bir giriş kapısıdır; dosya yolu, metadata ve template sinkindeki bağımsız güven hataları başka girişlerden de erişilebilir.

## Tamamlanma ve araç koşulu

Resmî kartın hedefi PHAR deserialization ile özel gadget zinciri üzerinden kod yürütme sağlayıp belirtilen eğitim dosyasını silmektir. Arşiv oluşturulmadı, kod yürütülmedi veya dosya silinmedi.

Kaynak PHAR oluşturucu, polyglot ve Twig bağlamı gerektirir. Bunlar oluşturulmadı, yüklenmedi veya yürütülmedi; PHP sürüm koşulu ayrıca doğrulanmalıdır.

İlgili dersler: [A21-05 - PHAR Sürüm Sınırı ve Deserialization Savunması](../academy/ps-a21-05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Resmî kamu lab açıklaması ve Solution okundu; bağlı dış araç ve medya içerikleri ayrıca incelenmedi. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-using-phar-deserialization-to-deploy-a-custom-gadget-chain)
