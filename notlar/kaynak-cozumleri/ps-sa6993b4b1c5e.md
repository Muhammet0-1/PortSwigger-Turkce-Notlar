---
id: ps-sa6993b4b1c5e
title: Senkron Sorguda Zaman Gözleminin Anlamı Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- PF07
- PF10
kaynaklar:
- https://portswigger.net/web-security/sql-injection/blind/lab-time-delays
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF07](../temeller/ps-pf07.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Senkron Sorguda Zaman Gözleminin Anlamı Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/sql-injection/blind/lab-time-delays) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Senkron sorguda uygulama, veritabanı işi bitmeden yanıtı tamamlamaz. Böylece normal içerik değişmese bile sorgunun çalışma süresi yanıt zamanına yansıyabilir. Bu nedensellik olanağı her yavaş yanıtın SQL enjeksiyonu olduğu anlamına gelmez; ağ, kuyruk ve bağlantı kurulması da ölçülen toplamın içindedir.

## Kamu çözümünün açıklamalı akışı

1. Kaynak sonuç ve hata içeriklerinin ayırt edici olmadığını, buna karşılık sorgunun senkron çalıştığını açıklar. Bu nedenle gözlem kanalı içerikten zamana kayar.
2. Yazılı çözüm cookie’ye bağlı sorgu davranışını kaynakta tanımlanan on saniyelik beklemeyle ilişkilendirir. Bekleme fonksiyonu, SQL ifadesi veya istek şablonu aktarılmaz.
3. Kaynak sonucu yanıt süresidir; bu görevde süre ölçülmedi. Parola, tablo içeriği veya oturum etkisi bu kartın son koşuluna eklenmez.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Sentetik zaman kayıtlarında normal ve koşula bağlı örneklerin dağılımı ayrılmalıdır; tek uç değer yeterli değildir. Ağ gecikmesinin iki grubu aynı yönde artırdığı negatif örnek, toplam süre ile sorgu etkisinin neden ayrı olduğunu gösterir.

## Yanlış pozitif ve alternatif açıklamalar

DNS/TLS kurulumu, kuyruk, yeniden deneme, rate limit, proxy timeout veya genel yük gecikme yaratabilir. On saniyeye yakın tek örnek kaynak mekanizmasını bağımsız kanıtlamaz.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Analitik değeri parametre olarak bağla. Sorgu zaman aşımı ve kaynak bütçesi yük etkisini azaltır; enjeksiyonu düzeltmez. Hata mesajını gizlemenin zaman kanalını kapatmadığını regresyon tasarımında hesaba kat.

## Yeniden test sınırı

Bu not canlı regresyon sonucu değildir. Sahte verili yerel bir test tasarımında normal işlevi, girdi/veri ayrımını ve ilgili gizlilik koşulunu ayrı doğrula; ayrıntılı hata veya zaman farkının kaybolması tek başına kök neden düzeltmesi sayılmaz.

## Alıştırmanın gerekçeli cevabı

Yanıt yaklaşık on saniyede geldiyse hangi iddia hâlâ kanıtlanmamıştır?

Gecikmenin kontrollü sorgu davranışından kaynaklandığı gösterilmemiştir. Normal süre, alternatif gecikme nedenleri ve kaynakta belirtilen veri akışı birlikte gerekir.

## Tamamlanma ve araç koşulu

Analitik izleme cookie’sinin senkron SQL sorgusunda kullanıldığı labda SQL enjeksiyonu nedeniyle on saniyelik yanıt gecikmesi oluşturulması istenir. Bu kart parola çıkarma veya hesap girişi istemez; burada gecikme üretilmedi.

Bu not yalnız kamu kaynağını yorumlar; Burp, lab oturumu, veri çıkarma veya giriş işlemi yürütülmedi. Çalıştırılabilir SQL, istek şablonu, parola ve otomasyon verilmez. 

İlgili dersler: [PF07 - SQL Veritabanında Yapı Değer ve Yetkiyi Ayırmak](../temeller/ps-pf07.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Kaynak okuma sınırı

Kart, varsa Note/Hint ve yazılı Solution gövdesi okundu; kod ve gizli değer blokları redakte edildi. Kavramsal akış kaynak çözümünün gerekçesidir; kontrol, savunma ve alıştırma editoryal öğretim ekidir. Hint’in bağlı cheat sheet’i açılmadı; kaynakta verilen gecikme hedefi gerçek ortamda yürütülmedi. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/sql-injection/blind/lab-time-delays)
