---
id: ps-sdcee2b799049
title: Asenkron İşlemde DNS Etkileşimini Sonuçtan Ayırmak Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- PF07
- PF07B
- PF10
kaynaklar:
- https://portswigger.net/web-security/os-command-injection/lab-blind-out-of-band
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF07](../temeller/ps-pf07.md), [PF07B](../temeller/ps-pf07b.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Asenkron İşlemde DNS Etkileşimini Sonuçtan Ayırmak Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/os-command-injection/lab-blind-out-of-band) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Geri bildirim işindeki komut asenkron çalışır; HTTP yanıtı komutun bitmesini beklemez. Erişilebilir bir dosya kanalı da olmadığında kaynak DNS etkileşimini ayrı gözlem düzlemi olarak kullanır. Callback varlığı ile callback’in incelenen uygulama işleminden geldiği iddiası ayrılmalıdır. Ayrıca bu labın DNS hedefi, komut çıktısının dışarı taşındığı veya hesap yetkisinin değiştiği anlamına gelmez.

## Kamu çözümünün açıklamalı akışı

1. Kaynak kartı asenkron çalışmayı ve webden okunabilir dosya kanalının yokluğunu belirtir; bu nedenle yanıt süresi veya gövdesi burada yeterli gözlem değildir.
2. Solution, geri bildirim alanında komut yorumlamasının DNS çözümleme davranışına bağlanmasını açıklar. Collaborator işareti kaynakta korelasyon içindir; bu not benzersiz domain veya çalıştırılabilir komut vermez.
3. Kaynağın Note bölümü, labı tamamlatan sorgu ile gerçek çalışmada Collaborator üzerinden sorguyu bağımsız doğrulama arasındaki farkı açıkça ayırır. Sorgu tasarlamak gözlenmiş etkileşim sayılmaz.
4. Lab firewall’u keyfî üçüncü taraf etkileşimini engeller; varsayılan public sunucu şartı bu eğitim ortamının sınırıdır. Başka sunucuya izin veya genel ürün davranışı olarak genişletilmez.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Normal geri bildirim işlemi ve eski/ilgisiz callback kayıtları ayırt edilmelidir. DNS kaydının zamanı ve korelasyonu önemlidir; HTTP 200 bağımsız etkileşim doğrulaması yerine geçmez.

**Pozitif kontrol:** Önce normal işlevin beklenen veriyi işlediği görülmelidir. Bu beklenen kontrol, bu görevde çalıştırılmış sonuç değildir.

**Negatif kontrol:** Veri shell sözdizimine dönüşmediğinde bu girişten istenmeyen DNS davranışı oluşmamalı; normal işlevin ağ gereksinimleri ayrı allowlist ile korunmalıdır.

## Yanlış pozitif ve alternatif açıklamalar

Güvenlik tarayıcısının yaptığı URL kontrolü, eski başka denemenin callback’i veya gözlem hizmetinin kendi sorgusu yanlış atfa yol açabilir. Etkileşim görülmemesi de asenkron gecikme, egress filtresi veya polling koşulları bilinmeden güvenlik kanıtı değildir.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Komut birleştirmesini kaldır ve dar API kullan; süreç ile ağ çıkışını işin gerçek gereksinimiyle sınırla. Ağ filtresi bu kanalı kapatabilir fakat yerel komut yorumlamasını tek başına onarmaz.

## Yeniden test sınırı

Normal işlev korunurken dış veri işlem sözdizimi oluşturmamalıdır. Aynı veri yolu ve gözlem kanalıyla kontrol yeniden tasarlanır; geçmiş kaynak çözümü uygulanmış regresyon sayılmaz.

## Alıştırmanın gerekçeli cevabı

Kaynak DNS sorgusuyla labı tamamlıyor. Bu, işletim sistemi kullanıcı adının ifşa edildiği anlamına gelir mi?

Hayır. Bu labın hedefi etkileşim üretimidir; çıktının alıcıya taşındığına ilişkin içerik kanıtı ayrı bir iddiadır ve sonraki labda ele alınır.

## Tamamlanma ve araç koşulu

Resmî hedef, kör komut enjeksiyonundan Burp Collaborator’a bir DNS sorgusu oluşturulmasıdır. Kaynak yalnız varsayılan public Collaborator sunucusunu kabul eder; burada etkileşim adresi üretilmedi veya DNS sorgusu yapılmadı.

Kaynağın Burp, Repeater, ürün görseli veya Collaborator işlemleri yalnız anlatılmıştır. Bu görevde komut yürütme, dosya yazma/okuma, DNS sorgusu veya canlı lab işlemi yapılmadı.

İlgili dersler: [PF07 - SQL Veritabanında Yapı Değer ve Yetkiyi Ayırmak](../temeller/ps-pf07.md) · [PF07B - Template ve Serialization Sınırlarını Okumak](../temeller/ps-pf07b.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kamu lab kartı ve Solution açıklaması sonuna kadar incelendi; kod örneklerinin amacı kavramsal olarak açıklandı. Kaynak saldırı dizeleri, gerçek dosya/oturum/kullanıcı değerleri ve benzersiz etkileşim adresleri kasaya alınmadı. Community videoları izlenmedi. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/os-command-injection/lab-blind-out-of-band)
