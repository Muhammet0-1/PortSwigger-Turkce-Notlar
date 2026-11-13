---
id: ps-s7894f7af9ec1
title: CSP report-uri Parametresinden Directive Enjeksiyonu Çözümü
tur: kaynak açıklaması
seviye: expert
on_kosullar:
- A15-02
- A15-09
- PF02
- PF05
- PF10
kaynaklar:
- https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-csp-bypass
kaynak_kontrol_tarihi: '2026-11-12'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A15-02](../academy/ps-a15-02.md), [A15-09](../academy/ps-a15-09.md), [PF02](../temeller/ps-pf02.md), [PF05](../temeller/ps-pf05.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-12  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# CSP report-uri Parametresinden Directive Enjeksiyonu Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-csp-bypass) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Arama girdisi HTML'e yansır fakat CSP normalde inline scripti engeller. Ayrı `token` parametresi CSP `report-uri` değerine filtrelenmeden katılırsa directive ayırıcı etkisiyle yeni `script-src-elem` policy parçası oluşturulabilir. Chrome'un bu policy yorumu script elementleri için inline iznini açabilir; lab bunu Chrome'a özgü diye sınırlar.

## Kamu çözümünün açıklamalı akışı

1. İlk zararsız arama ve sonra CSP tarafından engellenen PoC'yi ayır; response body reflection başarı değildir.
2. Proxyde `Content-Security-Policy` headerının `report-uri` token parametresini gösterdiğini kaynak çözümüne dayanarak kaydet.
3. Kamu Solution token üzerinden directive sınırını değiştirip `script-src-elem` için inline izni açar; tam query/payload dizisi burada yoktur.
4. Chrome'da policy'nin gerçekten değişmesi ve script uyarısının çalışması iki ayrı son gözlemdir; diğer browsera genelleme yapma.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Tokenın CSP headerında güvenli encode edildiği durum negatif policy kontrolü; aynı HTML girdisiyle normal CSP uyarıyı engellemelidir.

**Pozitif kontrol:** Kamu yanıtında report-uri tokenı CSP headerına taşınır.

**Negatif kontrol:** Sabit policy'de token yeni directive oluşturmaz, inline script engellenir.

## Yanlış pozitif ve alternatif açıklamalar

`report-uri` içinde token görünmesi tek başına yeni directive oluştuğunu veya browserın onu etkin policy saydığını kanıtlamaz.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

CSP başlığını kullanıcı girdisiyle string birleştirerek kurma; directive değerlerini sabit/validasyonlu oluştur, rapor uç noktası tokenını güvenli encode et ve CSP'yi response düzeyinde test et.

## Yeniden test sınırı

Token varyantı CSP headerında yeni directive üretmemeli; Chrome'da inline script engelli kalmalı, normal CSP raporlama korunmalı.

## Alıştırmanın gerekçeli cevabı

Bu labda iki injection yüzeyi vardır: HTML yansıması ve CSP headerına taşınan token. Header enjeksiyonu Chrome'da script-src-elem iznini değiştirirse HTML PoC yürür.

## Tamamlanma ve araç koşulu

Aynı requestin HTML yansımasını ve CSP headerını etkileyerek Chrome'da inline script izninin nasıl değişebildiğini anlamak.

Response headerı veya Chrome policy gerçek labda değiştirilmedi; arama isteği gönderilmedi.

İlgili dersler: [A15-02 - Reflected XSS İstek Yanıt ve Bağlam Kontrolü](../academy/ps-a15-02.md) · [A15-09 - CSP Kaynak Politikası XSS Azaltımı ve Tarayıcı Koşulları](../academy/ps-a15-09.md) · [PF02 - URL Encoding ve Parser Sırasını İzlemek](../temeller/ps-pf02.md) · [PF05 - HTML JavaScript DOM ve Source Sink Akışını Okumak](../temeller/ps-pf05.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Solution Chrome koşulunu, `report-uri` tokenını ve `script-src-elem` yorumunu açıklar. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-csp-bypass)
