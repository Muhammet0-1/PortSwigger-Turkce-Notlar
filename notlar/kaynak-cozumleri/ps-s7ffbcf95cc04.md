---
id: ps-s7ffbcf95cc04
title: LLM Araç Kapsamında Kullanıcı İşleminin Yetkisi Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A30-01
- A30-02
- A30-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/llm-attacks/lab-exploiting-llm-apis-with-excessive-agency
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A30-01](../academy/ps-a30-01.md), [A30-02](../academy/ps-a30-02.md), [A30-04](../academy/ps-a30-04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# LLM Araç Kapsamında Kullanıcı İşleminin Yetkisi Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/llm-attacks/lab-exploiting-llm-apis-with-excessive-agency) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Kaynakta destek LLM’ine ham SQL alan bir debug aracı verilmiştir. Modelin araç seçimi ile veri tabanı hesabının geniş yazma yetkisi birleşir. Sorun modelin SQL bilmesi değil, kullanıcı göreviyle sınırlandırılmamış aracın sunucu tarafından yürütülmesidir.

## Kamu çözümünün açıklamalı akışı

1. Araç envanteri ve kabul ettiği argümanlar incelenir; doğal dilde listelenen araç bilgisi gerçek araç erişimiyle ayrı değerlendirilir.
2. Kaynakta okuma davranışıyla tablo ve hedef kayıt ilişkisinin anlaşılması açıklanır; bu notta kullanıcı/parola değerleri tutulmaz.
3. Geniş debug aracının yazma işlemini uygulayabilmesi kök nedendir. Kaynak son koşulu kullanıcı kaydının kaldırılmasıdır; sohbet cevabı yerine kalıcı uygulama durumu gerekir.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal ürün sorgusu baseline’dır. Dar salt-okunur araçla aynı yazma isteğinin reddedilmesi savunma kontrolüdür. Savunma öncesi negatif kontrol, normal okuma görevinin kullanıcı kaydını değiştirmemesidir.

## Yanlış pozitif ve alternatif açıklamalar

LLM’in “sildim” demesi, SQL’in yürütülmesi veya commit edilmesi anlamına gelmez. API hatası ile son veri durumu birlikte değerlendirilir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Ham SQL aracını kaldır; amaç odaklı dar API, ayrı DB rolü ve sunucu tarafında kullanıcı/işlem yetkisi kullan.

## Yeniden test sınırı

Düzeltmeden sonra aynı akışta başlangıç ve etkiyi yeniden karşılaştır; geçmiş kaynak çözümü gerçek regresyon sonucu değildir.

## Alıştırmanın gerekçeli cevabı

Gerçek API erişimi ve yazma etkisi açık kalır; yalnız model çıktısı vardır.

## Tamamlanma ve araç koşulu

Kaynak labın son koşulu belirlenen lab kullanıcısının LLM üzerinden silinmesidir; bu not bir yürütme kaydı değildir.

Canlı LLM davranışı olasılıksaldır; kaynak sırası tek bir yanıtın garantisi değildir. Bu görevde model veya araç çağrısı yapılmadı.

İlgili dersler: [A30-01 - LLM Entegrasyonunda Metin, Araç Çağrısı ve Uygulama Yetkisi](../academy/ps-a30-01.md) · [A30-02 - Dolaylı Girdi ve LLM Çıktısında Veri ile Talimat Sınırı](../academy/ps-a30-02.md) · [A30-04 - AI Tarayıcılarında Güvenilmeyen Sayfa ve Araç Yetkisi](../academy/ps-a30-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu Solution gövdesi okundu; aşağıdaki anlatım özgün neden-sonuç açıklamasıdır. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/llm-attacks/lab-exploiting-llm-apis-with-excessive-agency)
