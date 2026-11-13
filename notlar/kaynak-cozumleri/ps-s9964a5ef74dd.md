---
id: ps-s9964a5ef74dd
title: ERB Metin Bağlamından Sunucu Yorumlamasına Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A22-02
- PF10
kaynaklar:
- https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-basic
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A22-02](../academy/ps-a22-02.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# ERB Metin Bağlamından Sunucu Yorumlamasına Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-basic) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Ürün mesajı template kaynağına birleştirilir. ERB ifade değerlendirmesi native Ruby yetkilerine geçiş sağlayabilir; metin yansıması ile yürütme ayrılır.

## Kamu çözümünün açıklamalı akışı

1. Ürün ayrıntısı sonrası gösterilen mesajın giriş parametresini ve normal çıktıyı ilişkilendir.
2. Kaynak çözüm zararsız matematik ifadesinin sonucunu server renderında gözleyerek literal yansımadan ayırır; taşıma URL-encodedır.
3. ERB/Ruby yöntem yetkisi kaynak belgelerden belirlenir; çözümdeki işletim sistemi etkisi resmî dosya son durumuyla tamamlanır. Bu işlem burada yürütülmedi.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Düz mesaj literal görünür; geçerli ifade deterministik sonuç üretir. Aynı mesajı template verisi olarak geçirmek yorumlanmayı kesen savunma kontrolüdür.

## Yanlış pozitif ve alternatif açıklamalar

Tarayıcı DOM değişimi server SSTI olmayabilir. Aritmetik değerlendirmesi RCE’nin ayrıca erişilebilir olduğunu kanıtlamaz.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Mesajı sabit template’in veri alanına geçir; kullanıcı metnini ERB kaynağına birleştirme.

## Yeniden test sınırı

Normal render korunurken aynı dış girdinin veri olarak kaldığını ve bu nota özgü hassas nesne/sink yolunun kesildiğini ayrı ölç. Burada gerçek yeniden test yapılmadı.

## Alıştırmanın gerekçeli cevabı

Ara matematik sonucu yorumlamayı destekler; sunucu yöntemine erişim ve gerçek dosya son durumu ayrı aşamalardır.

## Tamamlanma ve araç koşulu

Resmî kartın hedefi ERB belgelerinden kod yürütme yeteneğini anlamak ve belirtilen eğitim dosyasını silmektir. Kod veya dosya işlemi yapılmadı.

Burp/renderer gözlemleri resmî kaynak yöntemidir; bu üretimde runtime veya hedef işlemi yapılmadı.

İlgili dersler: [A22-02 - SSTI Tespitinde Bağlam Motor ve Karşıörnek](../academy/ps-a22-02.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Resmî lab kartı, varsa Hint/Warning ve Solution gövdesi okundu. Harici exploit veya motor belgesi bu kaynak okumasıyla tamamen incelenmiş sayılmaz. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-basic)
