---
id: ps-laf34f0e0b438
title: Uzantı Kontrolü ile Sonlandırıcı Yorumunun Ayrılması
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A04-01
- A04-02
kaynaklar:
- https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A04-01](../academy/ps-a04-01.md), [A04-02](../academy/ps-a04-02.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Uzantı Kontrolü ile Sonlandırıcı Yorumunun Ayrılması

## Lab kartı ve öğrenme hedefi

**Resmî başlık:** File path traversal, validation of file extension with null byte bypass  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass)

Dosya adının sonunu doğrulayan katman ile yolu tüketen katmanın farklı sonlandırıcı yorumlarını ayırmak. Önce [A04-01 - Dosya Nesnesi Yol Dili ve Depolama Sınırı](../academy/ps-a04-01.md) ve [A04-02 - Yol Doğrulamasında Dönüşüm Sırası ve Filtre Ayrışması](../academy/ps-a04-02.md). Kaynak labın hedefi kendisine ait /etc/passwd içeriğidir; yerel bilgisayardaki aynı adlı dosya bu görevin hedefi değildir ve okunmadı.

## Çözüme bakmadan çalışma kartı

Normal ürün görsel isteğini, hangi alanın dosyayı seçtiğini ve olağan response'u tanımla. Ham değer, web parser çıktısı, kontrol edilen değer ve dosya API'sinin girdisi için ayrı sütun aç. Bir alanı değiştirirken endpoint/metot/hesap koşulunu koru. Uygulama değiştiriyor mu, reddediyor mu, yoksa farklı dosyaya mı gidiyor sorularını ayrı cevapla.

Pozitif kontrol normal görselin çalışmasıdır. Negatif sonucun nedeni bilinmeyen ad, izin reddi, parse hatası veya boş dosya olabilir. Hiçbirini yalnız HTTP durum kodundan kesinleştirme. Dosya içeriği etkisi gösterilmeden yalnız hata metnini traversal kanıtı sayma.

## Artan ipuçları

> **Tip:** İpucu 1
> Kontrol edilen uzantı hangi metinde bulunuyor?

> **Tip:** İpucu 2
> Katmanlar yol uzunluğunu aynı biçimde mi ele alıyor?

> **Tip:** İpucu 3
> Bu labın tarihsel/özel davranışını modern bütün runtime'lara genelleme.

## Alıştırma

Güncel runtime null girdisini reddetti. Labın kaynak çözümü yanlış mı?

Cevabını yazdıktan sonra [Ayrı açıklamalı çözüm](../kaynak-cozumleri/ps-saf34f0e0b438.md). Düzeltme için [A04-03 - Yol Bileşeniyle Kök Kontrolü ve Yarış Sınırı](../academy/ps-a04-03.md).

## Araç ve ilerleme sınırı

Manuel görsel isteği karşılaştırması için Burp Community/Professional yeterlidir; hazır Intruder payload listesi bu öğrenmenin zorunlu ön koşulu değildir. Bu görevde Repeater, Intruder veya lab instance çalıştırılmadı. Kamu giriş/çözüm metni okundu, rehber hazırlandı; canlı lab, kullanıcı öğrenmesi ve Academy hesap ilerlemesi doğrulanmadı. Gerçek dosya içerikleri veya secret değerleri kalıcı nota alınmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass)
