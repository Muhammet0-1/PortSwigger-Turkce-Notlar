---
id: ps-se0e0284f5cc1
title: Java Bağımlılık Zinciri ve Üreteç Hedef Ayrımı Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A21-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-exploiting-java-deserialization-with-apache-commons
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

# Java Bağımlılık Zinciri ve Üreteç Hedef Ayrımı Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-exploiting-java-deserialization-with-apache-commons) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Session Java nesnesini yükler; hedefteki Apache Commons Collections sınıfları hazır zincirin veri yolunu sağlar. Yerel üretim başarısı hedefte yürütmeyi kanıtlamaz.

## Kamu çözümünün açıklamalı akışı

1. Cookie’nin Java serialization taşıdığını belirle; kaynak kartındaki Commons Collections önkoşulunu kaydet.
2. Kaynak çözüm ysoserial CommonsCollections4 zincirini seçer. Java16+ için modül erişim seçenekleri yerel üretici koşuludur.
3. Üretilen byte akışının Base64 ve URL taşıması doğru olmalıdır; sunucunun zinciri çalıştırması ve resmî dosya son durumu ayrı doğrulanır.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Değişmemiş Java nesnesi normal oturumu korur. Hedefte olmayan veya zinciri kırılmış sınıf akışı etki üretmemelidir; encoding hatası ayrı tutulur.

## Yanlış pozitif ve alternatif açıklamalar

Üreteçte modül erişim exceptionı hedef filtrelemesi değildir. Hedefte sınıf sürümü/classpath farkı zinciri kesebilir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Güvenilmeyen Java nesnesi kabulünü kaldır; dar veri şeması kullan; sınıf filtresi ve kütüphane güncellemelerini ek katman olarak uygula.

## Yeniden test sınırı

Normal işlev korunurken bu nottaki kaynak akışının güven sınırında kesildiğini ve ikinci sink varsa onun da güvenli kaldığını ayrı kanıtla. Burada gerçek regresyon çalıştırılmadı.

## Alıştırmanın gerekçeli cevabı

Araç başarılı çıktı verdiğinde hangi kanıt hâlâ eksiktir?

Hedefte yükleme, zincir ulaşılabilirliği ve somut son etki kanıtı eksiktir.

## Tamamlanma ve araç koşulu

Resmî kartın hedefi üçüncü taraf araçla uygun serileştirilmiş nesneyi üretip uygulamaya kabul ettirerek belirtilen eğitim dosyasını silmektir. Üreteç veya payload çalıştırılmadı; dosya silinmedi.

Kaynak ysoserial ve Java sürümüne bağlı modül seçenekleri gerektirir. Araç indirilmedi veya çalıştırılmadı.

İlgili dersler: [A21-04 - Gadget Zincirinde Kaynak Kanca ve Sink Bağı](../academy/ps-a21-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Resmî kamu lab açıklaması ve Solution okundu; bağlı dış araç ve medya içerikleri ayrıca incelenmedi. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-exploiting-java-deserialization-with-apache-commons)
