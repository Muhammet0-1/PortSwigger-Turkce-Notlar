---
id: ps-la3b5bfcbbfef
title: Ek URL Çözümünün Kontrolden Sonra Anlamı Değiştirmesi
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A04-01
- A04-02
kaynaklar:
- https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode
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

# Ek URL Çözümünün Kontrolden Sonra Anlamı Değiştirmesi

## Lab kartı ve öğrenme hedefi

**Resmî başlık:** File path traversal, traversal sequences stripped with superfluous URL-decode  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Kamu lab açıklaması](https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode)

Kontrolden sonra yapılan ek URL çözümünün değerlendirilen nesneyi değiştirmesini izlemek. Önce [A04-01 - Dosya Nesnesi Yol Dili ve Depolama Sınırı](../academy/ps-a04-01.md) ve [A04-02 - Yol Doğrulamasında Dönüşüm Sırası ve Filtre Ayrışması](../academy/ps-a04-02.md). Kaynak labın hedefi kendisine ait /etc/passwd içeriğidir; yerel bilgisayardaki aynı adlı dosya bu görevin hedefi değildir ve okunmadı.

## Çözüme bakmadan çalışma kartı

Normal ürün görsel isteğini, hangi alanın dosyayı seçtiğini ve olağan response'u tanımla. Ham değer, web parser çıktısı, kontrol edilen değer ve dosya API'sinin girdisi için ayrı sütun aç. Bir alanı değiştirirken endpoint/metot/hesap koşulunu koru. Uygulama değiştiriyor mu, reddediyor mu, yoksa farklı dosyaya mı gidiyor sorularını ayrı cevapla.

Pozitif kontrol normal görselin çalışmasıdır. Negatif sonucun nedeni bilinmeyen ad, izin reddi, parse hatası veya boş dosya olabilir. Hiçbirini yalnız HTTP durum kodundan kesinleştirme. Dosya içeriği etkisi gösterilmeden yalnız hata metnini traversal kanıtı sayma.

## Artan ipuçları

> **Tip:** İpucu 1
> Ham query ve decoded parametre görünümünü karıştırma.

> **Tip:** İpucu 2
> Kontrol hangi çözüm turunun çıktısını görüyor?

> **Tip:** İpucu 3
> Sonradan eklenen çözüm çağrısı dosya API'sinin girdisini değiştirebilir.

## Alıştırma

A31-01'in %2526 örneği bu labın çözülmesini kanıtlar mı?

Cevabını yazdıktan sonra [Ayrı açıklamalı çözüm](../kaynak-cozumleri/ps-sa3b5bfcbbfef.md). Düzeltme için [A04-03 - Yol Bileşeniyle Kök Kontrolü ve Yarış Sınırı](../academy/ps-a04-03.md).

## Araç ve ilerleme sınırı

Manuel görsel isteği karşılaştırması için Burp Community/Professional yeterlidir; hazır Intruder payload listesi bu öğrenmenin zorunlu ön koşulu değildir. Bu görevde Repeater, Intruder veya lab instance çalıştırılmadı. Kamu giriş/çözüm metni okundu, rehber hazırlandı; canlı lab, kullanıcı öğrenmesi ve Academy hesap ilerlemesi doğrulanmadı. Gerçek dosya içerikleri veya secret değerleri kalıcı nota alınmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode)
