---
id: ps-s60d8acda6546
title: Absolute Request Target ile Host Kontrolünün Ayrışması Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A24-02
- PF10
kaynaklar:
- https://portswigger.net/web-security/host-header/exploiting/lab-host-header-ssrf-via-flawed-request-parsing
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A24-02](../academy/ps-a24-02.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Absolute Request Target ile Host Kontrolünün Ayrışması Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-ssrf-via-flawed-request-parsing) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Doğrulayıcı absolute request-target authority’sini kontrol ederken router Host değerini tüketir. Aynı istek iki bileşene farklı hedef anlatır.

## Kamu çözümünün açıklamalı akışı

1. Normal origin-form istekte Host değişimi engellenir; absolute-form ile siteye erişimin devam etmesi parser ayrımı için karşılaştırmadır.
2. Kaynak çözüm izinli absolute URL ile farklı Host’u birleştirip Collaborator HTTP etkileşimiyle upstream seçimini doğrular; timeout yalnız sinyaldir.
3. Labın tanımlı özel aralığında panel tespit edilir; absolute request-target üzerinde panel/eylem yolu korunurken Host routing hedefi olarak kalır.
4. Panel session ve CSRF alanlarıyla korunan istek kurulur; resmî hesap son durumu sonuçtur.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Aynı authority ile origin-form/absolute-form normal işlev kontrolüdür. Yalnız ayrışmış iki authority’nin farklı route üretmesi kusurun bağını gösterir.

## Yanlış pozitif ve alternatif açıklamalar

Absolute URL kabulü tek başına SSRF değildir. URL’nin doğrulanması ile Host’un route’u etkilemesi birlikte gösterilmelidir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Tek canonical authority çıkar; çelişen request-target/Host’u reddet; router yalnız yapılandırılmış upstream kullansın.

## Yeniden test sınırı

Normal işlemin korunduğunu ve bu nota özgü authority tüketicisinin yalnız doğrulanmış kaynağa bağlı kaldığını ölç; burada gerçek yeniden test yapılmadı.

## Alıştırmanın gerekçeli cevabı

Kontrol edilen alan ile kullanılan alan farklı olduğu için tek bir allowlist kontrolü bütün isteği güvenli kılmaz.

## Tamamlanma ve araç koşulu

Resmî kartın hedefi amaçlanan hostun ayrıştırılmasındaki kusur üzerinden labın belirttiği özel ağ aralığındaki yönetim paneline ulaşmak ve belirtilen eğitim kullanıcısını silmektir. Ağ isteği veya hesap işlemi yapılmadı.

Kaynak Note public Collaborator koşulunu açıklar; gerçek dış/iç ağ etkileşimi ve Intruder çalıştırılması yapılmadı.

İlgili dersler: [A24-02 - Host Doğrulamasında Parser ve Proxy Uyuşmazlığı](../academy/ps-a24-02.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Resmî kamu lab açıklaması ve Solution okundu; bağlı community videoları incelenmedi. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/host-header/exploiting/lab-host-header-ssrf-via-flawed-request-parsing)
