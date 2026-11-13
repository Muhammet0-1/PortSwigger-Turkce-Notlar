---
id: ps-l1e49cdcc7fb5
title: Mutlak Yol ile Göreli Yol Filtresini Ayırmak
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A04-01
- A04-02
kaynaklar:
- https://portswigger.net/web-security/file-path-traversal/lab-absolute-path-bypass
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

# Mutlak Yol ile Göreli Yol Filtresini Ayırmak

## Lab kartı ve öğrenme hedefi

**Resmî başlık:** File path traversal, traversal sequences blocked with absolute path bypass  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/file-path-traversal/lab-absolute-path-bypass)

Göreli yol öğelerini engellemenin mutlak yol kabulünü otomatik engellemediğini anlamak. Önce [A04-01 - Dosya Nesnesi Yol Dili ve Depolama Sınırı](../academy/ps-a04-01.md) ve [A04-02 - Yol Doğrulamasında Dönüşüm Sırası ve Filtre Ayrışması](../academy/ps-a04-02.md). Kaynak labın hedefi kendisine ait /etc/passwd içeriğidir; yerel bilgisayardaki aynı adlı dosya bu görevin hedefi değildir ve okunmadı.

## Çözüme bakmadan çalışma kartı

Normal ürün görsel isteğini, hangi alanın dosyayı seçtiğini ve olağan response'u tanımla. Ham değer, web parser çıktısı, kontrol edilen değer ve dosya API'sinin girdisi için ayrı sütun aç. Bir alanı değiştirirken endpoint/metot/hesap koşulunu koru. Uygulama değiştiriyor mu, reddediyor mu, yoksa farklı dosyaya mı gidiyor sorularını ayrı cevapla.

Pozitif kontrol normal görselin çalışmasıdır. Negatif sonucun nedeni bilinmeyen ad, izin reddi, parse hatası veya boş dosya olabilir. Hiçbirini yalnız HTTP durum kodundan kesinleştirme. Dosya içeriği etkisi gösterilmeden yalnız hata metnini traversal kanıtı sayma.

## Artan ipuçları

> **Tip:** İpucu 1
> Normal filename değerinin göreli veya mutlak olmasını ayır.

> **Tip:** İpucu 2
> Filtre yalnız yukarı çıkma öğelerini mi denetliyor?

> **Tip:** İpucu 3
> Bir dosya API'si mutlak parça alırsa önceki base nasıl etkilenir?

## Alıştırma

../ içermeyen her değer güvenli dosya adı mıdır?

Cevabını yazdıktan sonra [Ayrı açıklamalı çözüm](../kaynak-cozumleri/ps-s1e49cdcc7fb5.md). Düzeltme için [A04-03 - Yol Bileşeniyle Kök Kontrolü ve Yarış Sınırı](../academy/ps-a04-03.md).

## Araç ve ilerleme sınırı

Manuel görsel isteği karşılaştırması için Burp Community/Professional yeterlidir; hazır Intruder payload listesi bu öğrenmenin zorunlu ön koşulu değildir. Bu görevde Repeater, Intruder veya lab instance çalıştırılmadı. Kamu giriş/çözüm metni okundu, rehber hazırlandı; canlı lab, kullanıcı öğrenmesi ve Academy hesap ilerlemesi doğrulanmadı. Gerçek dosya içerikleri veya secret değerleri kalıcı nota alınmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/file-path-traversal/lab-absolute-path-bypass)
