---
id: ps-scd2fdb327b4d
title: Oturum Nesnesindeki Yetki Bayrağını Sunucu Kararına Bağlamak Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A21-02
- PF10
kaynaklar:
- https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-modifying-serialized-objects
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A21-02](../academy/ps-a21-02.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Oturum Nesnesindeki Yetki Bayrağını Sunucu Kararına Bağlamak Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-modifying-serialized-objects) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Session cookie taşıma kodlaması açıldığında PHP nesnesindeki admin booleanı sunucu yetki kararına taşınır. Kök neden client durumunun yetki otoritesi sayılmasıdır.

## Kamu çözümünün açıklamalı akışı

1. Normal girişten sonraki cookie katmanlarını Inspector ile ayır; yeniden encode edilmiş değişmemiş değer baseline olmalıdır.
2. Kaynak çözüm boolean yetki alanını değiştirirken sınıfı ve diğer alanları sabit tutar; Inspector yeniden taşıma kodlamasını yapar.
3. Yanıttaki yönetim bağlantısı ara gözlemdir; yönetim sayfasında korunan eylemin yetkisi ve resmî son durum ayrı değerlendirilir.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Değişmemiş kayıtta normal hesap görünür. Aynı geçerli nesnede yetki bayrağı kapalıyken idari işlem erişilememelidir; yalnız flag değişince açılması bağı kurar.

## Yanlış pozitif ve alternatif açıklamalar

Menü linki HTML olarak görünse de backend izin vermeyebilir. Eski admin cookie veya farklı oturum sonucu kirletebilir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Yetkiyi sunucu kullanıcı kaydından belirle; client nesnesindeki ayrıcalığı yok say; yerel nesne yüklemeyi dar session kimliğiyle değiştir.

## Yeniden test sınırı

Normal işlev korunurken bu nottaki kaynak akışının güven sınırında kesildiğini ve ikinci sink varsa onun da güvenli kaldığını ayrı kanıtla. Burada gerçek regresyon çalıştırılmadı.

## Alıştırmanın gerekçeli cevabı

Yalnız menü görünmesi neden son kanıt değildir?

Menü sunumu ile korunan eylemin sunucu kontrolü farklıdır; nihai tamamlanma durumu gerekir.

## Tamamlanma ve araç koşulu

Kaynak hedefi idari yetki kazanıp yalnız eğitim labındaki belirtilen hesabı kaldırmaktır; burada hesap işlemi yapılmadı.

Burp Inspector/Decoder ve Repeater kaynak yöntemidir; araç çalıştırılmadı.

İlgili dersler: [A21-02 - Serileştirilmiş Alanlarda Biçim Tür ve Yetki Kanıtı](../academy/ps-a21-02.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Resmî kamu lab açıklaması ve Solution okundu; bağlı dış araç ve medya içerikleri ayrıca incelenmedi. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/deserialization/exploiting/lab-deserialization-modifying-serialized-objects)
