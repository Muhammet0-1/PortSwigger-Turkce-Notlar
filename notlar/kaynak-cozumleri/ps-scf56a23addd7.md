---
id: ps-scf56a23addd7
title: Ruby Marshal Zincirinde Doküman ve Sürüm Koşulları Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A21-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-exploiting-ruby-deserialization-using-a-documented-gadget-chain
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A21-04](../academy/ps-a21-04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Ruby Marshal Zincirinde Doküman ve Sürüm Koşulları Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-exploiting-ruby-deserialization-using-a-documented-gadget-chain) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Marshal nesnesinin yüklenmesi Ruby/Rails ortamındaki mevcut sınıf ve yöntemleri tetikler. Harici zincirin sürüm koşulları hedefle uyumlu olmalıdır; Marshal formatını tanımak RCE kanıtı değildir.

## Kamu çözümünün açıklamalı akışı

1. Normal session değerinin Ruby Marshal ve taşıma kodlamasını ayır.
2. Resmî çözüm Ruby2.x–3.x için dokümante edilmiş zinciri işaret eder; üretici scriptte hedef davranış ve Base64 çıktı uyarlanır. Harici script burada açılmadı/çalıştırılmadı.
3. Kaynak akış çıktıyı cookie taşımasına URL-encode ederek verir; hedefteki etkiyi yalnız resmî son durum kanıtlar.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal Marshal nesnesinin yeniden encode edilmesi oturumu korur. Zincirin tetikleyici bağlantısı olmayan geçerli nesne hedef etkiyi üretmemelidir.

## Yanlış pozitif ve alternatif açıklamalar

Ruby sürüm etiketi kütüphane sınıflarının tamamını garanti etmez. Üretecin yerelde hata vermesi hedef davranışı değildir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Güvenilmeyen Marshal yüklemesini kaldır; düz veri şeması ve sunucu session kaydı kullan; bağımlılık ve yükleme yollarını daralt.

## Yeniden test sınırı

Normal işlev korunurken bu nottaki kaynak akışının güven sınırında kesildiğini ve ikinci sink varsa onun da güvenli kaldığını ayrı kanıtla. Burada gerçek regresyon çalıştırılmadı.

## Alıştırmanın gerekçeli cevabı

Dokümante zinciri görmek niçin hedef için yeterli değildir?

Doküman belirli runtime ve sınıf koşullarını varsayar; hedefteki nesne grafiği ve etki ayrıca doğrulanır.

## Tamamlanma ve araç koşulu

Kaynak hedefi dokümante edilmiş Ruby zinciriyle lab dosyasının kaldırılmasıdır.

Resmî çözüm harici Ruby zincir scripti kullanır; bağlantı içeriği veya üreteç çalıştırılmadı.

İlgili dersler: [A21-04 - Gadget Zincirinde Kaynak Kanca ve Sink Bağı](../academy/ps-a21-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Resmî kamu lab açıklaması ve Solution okundu; bağlı dış araç ve medya içerikleri ayrıca incelenmedi. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-exploiting-ruby-deserialization-using-a-documented-gadget-chain)
