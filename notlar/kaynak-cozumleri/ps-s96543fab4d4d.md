---
id: ps-s96543fab4d4d
title: Java ReadObject Alanından SQL Hata Kanalına Çözümü
tur: kaynak açıklaması
seviye: expert
on_kosullar:
- A21-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-developing-a-custom-gadget-chain-for-java-deserialization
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

# Java ReadObject Alanından SQL Hata Kanalına Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-developing-a-custom-gadget-chain-for-java-deserialization) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Açığa çıkan ProductTemplate.readObject kodu id alanını SQL metnine birleştirir. Deserialization girişi SQL injectiona bağlanır; sonuç hata mesajına veri yansıtan ikincil kanaldır.

## Kamu çözümünün açıklamalı akışı

1. Kaynak çözüm backup dizinindeki session ve ProductTemplate sınıflarını okuyarak özel readObject metodunu bulur.
2. Alan→SQL birleştirme akışı çıkarılır; geçerli sınıfın serialization üretimi ile binary uzunlukların tutarlılığı sağlanır.
3. Kaynak hata davranışından PostgreSQL sorgu yapısını, kolon sayısını ve tür sınırını ayırır; hataya dönüşen tür dönüşümüyle hassas verinin yansımasını kullanır.
4. Yönetici kimliğine geçiş ve belirtilen lab eylemi son tamamlanma aşamasıdır. Burada SQL isteği veya parola alma yapılmadı.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Geçerli normal id beklenen ürün sorgusudur. Aynı nesnede sorgu yapısını değiştirmeyen işaret yalnız veri olmalıdır; malformed Java stream SQL etkisini ölçmez.

## Yanlış pozitif ve alternatif açıklamalar

Java parser exceptionı SQL exceptionı değildir. Genel DB hatası hassas veri sızıntısını tek başına göstermez; HTTP hata gövdesinin gerçek içeriği gerekir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Client nesne yüklemesini kaldır; sorguyu parametrele; hata ayrıntılarını dışarı verme; backup kaynak ifşasını kapat.

## Yeniden test sınırı

Normal işlev korunurken bu nottaki kaynak akışının güven sınırında kesildiğini ve ikinci sink varsa onun da güvenli kaldığını ayrı kanıtla. Burada gerçek regresyon çalıştırılmadı.

## Alıştırmanın gerekçeli cevabı

Bu zincirde tek güvenlik açığı var mı?

Hayır; nesne enjeksiyonu SQL sinkine girişi sağlar, sorgu birleştirmesi ve hata ifşası etkiyi genişletir.

## Tamamlanma ve araç koşulu

Resmî kartın hedefi kaynak koduna erişip özel gadget zinciriyle yönetici parolasını elde etmek, yönetici hesabına giriş yapmak ve belirtilen eğitim kullanıcısını silmektir. Parola elde edilmedi; giriş veya hesap işlemi yapılmadı.

Kaynak Java serialization üreteci veya Hackvertor ile biçim yönetimini anlatır. Program ve SQL çalıştırılmadı; parola saklanmadı.

İlgili dersler: [A21-04 - Gadget Zincirinde Kaynak Kanca ve Sink Bağı](../academy/ps-a21-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Resmî kamu lab açıklaması ve Solution okundu; bağlı dış araç ve medya içerikleri ayrıca incelenmedi. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-developing-a-custom-gadget-chain-for-java-deserialization)
