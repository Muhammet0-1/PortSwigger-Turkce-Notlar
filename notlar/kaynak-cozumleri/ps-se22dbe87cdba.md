---
id: ps-se22dbe87cdba
title: Özel Kullanıcı Nesnesinde Avatar ve Temizleme Durum Zinciri Çözümü
tur: kaynak açıklaması
seviye: expert
on_kosullar:
- A22-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-with-a-custom-exploit
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A22-04](../academy/ps-a22-04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** expert  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Özel Kullanıcı Nesnesinde Avatar ve Temizleme Durum Zinciri Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-with-a-custom-exploit) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Preferred-name template bağlamı user nesnesinin setAvatar ve gdprDelete davranışlarına erişir. İlk yöntem yol durumunu değiştirir, ikinci yöntem o durumu dosya temizleme sinkine taşır.

## Kamu çözümünün açıklamalı akışı

1. Yorum ve tercih edilen ad akışı template erişimini sağlar; geçersiz avatar hatası setAvatar metodunu ve kaynak dosya yolunu ifşa eder.
2. Kaynak çözüm setAvatar için yol ve MIME argümanını tamamlar; yorum renderı yöntemi çalıştırır, avatar okuma yolu seçilen dosyayı döndürür.
3. Açığa çıkan kullanıcı sınıfı kaynak kodu gdprDelete metodunun avatar temizliğini gösterir; kaynak çözüm hedef yolu avatar durumu yapıp render eder.
4. Ardından temizleme yöntemi ayrı renderda tetiklenir ve resmî dosya son durumu oluşur. Sıra ve yan etkiler nedeniyle kaynak Warning labı bozma riskini vurgular.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal avatar yükleme/okuma işlev baseline’ıdır. Yolu değiştirmeden temizlik normal avatarı etkiler; temizlik çağrısı olmadan yol değişimi aynı silme sonucunu üretmemelidir.

## Yanlış pozitif ve alternatif açıklamalar

Avatarın görünmemesi hedef dosyanın silindiğini kanıtlamaz. Template’in kaydedilmesi renderın çalıştığı anlamına gelmez; eski state sonucu kirletebilir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Yan etkili user nesnesini template scope’dan çıkar; dosya kimliği/sahipliğini sunucuda doğrula; rendererı salt okunur veriyle besle.

## Yeniden test sınırı

Normal render korunurken aynı dış girdinin veri olarak kaldığını ve bu nota özgü hassas nesne/sink yolunun kesildiğini ayrı ölç. Burada gerçek yeniden test yapılmadı.

## Alıştırmanın gerekçeli cevabı

Bu örnekte iki yöntem arasındaki kalıcı yol durumu zincirin parçasıdır; yalnız yöntem isimlerini listelemek mekanizmayı açıklamaz.

## Tamamlanma ve araç koşulu

Kaynak hedefi özel nesne yöntemleriyle labın belirlediği dosyayı kaldırmaktır; yöntem veya dosya işlemi yapılmadı.

Kaynak Warning yöntem çağrılarının lab örneğini bozabileceğini belirtir. Gerçek avatar, kaynak dosya veya temizleme çağrısı yapılmadı.

İlgili dersler: [A22-04 - Sandbox ve Özel Nesne Zincirlerinde Savunma](../academy/ps-a22-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Resmî lab kartı, varsa Hint/Warning ve Solution gövdesi okundu. Harici exploit veya motor belgesi bu kaynak okumasıyla tamamen incelenmiş sayılmaz. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (2) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/server-side-template-injection/exploiting/lab-server-side-template-injection-with-a-custom-exploit)
