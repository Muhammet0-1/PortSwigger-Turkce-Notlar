---
id: ps-se09f1b1768bb
title: Asenkron Dış Kanalda Veri ve Hesap Etkisini Ayırmak Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- PF07
- PF10
- PF03
kaynaklar:
- https://portswigger.net/web-security/sql-injection/blind/lab-out-of-band-data-exfiltration
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kamu çözümü açıklandı; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF07](../temeller/ps-pf07.md), [PF10](../temeller/ps-pf10.md), [PF03](../temeller/ps-pf03.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kamu çözümü açıklandı; canlı lab/login/Burp yok  

# Asenkron Dış Kanalda Veri ve Hesap Etkisini Ayırmak Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/sql-injection/blind/lab-out-of-band-data-exfiltration) kaynak alınmıştır. Lab kartı, varsa Note/Hint ve Solution gövdesi okundu. Aşağıdaki akış açıklamadır; lab başlatma veya hesabı tamamlama kaydı değildir. Exact payload, geçici host, credential, token ve gerçek kullanıcı değeri saklanmadı.

## Mekanizma ve güven sınırı

Bu lab dış kanalın sadece varlığını değil hassas veri taşıma etkisini ele alır. SQL yorumlama ile XML işleme davranışı birleştiğinde normal HTTP yanıtına girmeyen veri dış etkileşimde görünebilir. Asenkron işleme ve gözlem hizmetinin kayıt sunma zamanı farklıdır; bekleyen kayıt yokluğu, işin hiç çalışmadığının kesin kanıtı değildir.

## Kamu çözümünün açıklamalı akışı

1. Kaynak analitik işin yanıttan bağımsız çalıştığını ve veriyi dış etkileşimde görebildiğini açıklar. Normal sayfanın değişmemesi gizlilik güvencesi değildir.
2. Yazılı çözüm SQL ile XML işleme davranışını ilişkilendirir; bu not veri taşıyan alan adı kurma yöntemi, XML veya SQL ifadesi üretmez.
3. Kaynak DNS ve HTTP gözlemlerini, gecikmeli kayıt görünürlüğünü ve etkileşimdeki verinin yorumunu anlatır. Polling zamanı ile uygulamanın iş zamanı ayrı nedensellik halkalarıdır.
4. Kart belirtilen yönetici hesabına girişle tamamlanır. Etkileşimin oluşması, içeriğin doğru hesap verisi olması ve başarılı oturum üç ayrı iddiadır.

Bu sıra kaynak açıklamasını yorumlar. Adımlar canlı isteğe dönüştürülmedi; browser, proxy ve lab durumu gözlemi yapılmadı.

## Pozitif ve negatif kontrol

Sentetik kanıt örneğinde verisiz dış etkileşim, bilinen sahte işaret taşıyan etkileşim ve oturum sonucu ayrı tutulmalıdır. Negatif kontrol eski işin kaydı veya gözlemcinin kendi trafiğidir; bunlar yeni veri ifşası olarak sayılmaz.

## Yanlış pozitif ve alternatif açıklamalar

Gecikmeli polling, DNS önbelleği, önceki lab işinin kaydı ve yanlış kayıt ilişkilendirme yanıltabilir. Dış etkileşimde bir metin olması onun güncel parola veya belirtilen hesaba ait veri olduğunu göstermez.

İşaretin görünmesi, isteğin kabulü ve etki farklı kanıt düzeyleridir. Resmî son durum ancak yetkili bir laboratuvar çalışmasında ayrıca gözlenebilir.

## Düzeltme

Sorgu parametreleme, analitik rolünün hesap verisinden ayrılması ve gereksiz XML/ağ özelliklerinin kapatılması birlikte gerekir. Sunucu çıkışını sınırla; parolayı uygun hash’le sakla ve log/telemetride hassas değerleri çoğaltma.

## Yeniden test sınırı

Bu not canlı regresyon sonucu değildir. Sahte verili yerel bir test tasarımında normal işlevi, girdi/veri ayrımını ve ilgili gizlilik koşulunu ayrı doğrula; ayrıntılı hata veya zaman farkının kaybolması tek başına kök neden düzeltmesi sayılmaz.

## Alıştırmanın gerekçeli cevabı

Dış etkileşim gözlendi ama hesap girişi yok; hangi sonuçlar yazılabilir?

Yalnız doğru işleme bağlanan etkileşim ve kanıtı varsa içerik ifşası anlatılabilir. Kaynak kartının yönetici oturumu son koşulu tamamlandı sayılamaz.

## Tamamlanma ve araç koşulu

Analitik izleme cookie’sinin asenkron sorguda kullanıldığı labda belirtilen yönetici hesabının parolasının dış kanal üzerinden öğrenilmesi ve ardından o hesapla giriş yapılması istenir. Hassas değer ve etkileşim adresi saklanmaz.

Bu not yalnız kamu kaynağını yorumlar; Burp, lab oturumu, veri çıkarma veya giriş işlemi yürütülmedi. Çalıştırılabilir SQL, istek şablonu, parola ve otomasyon verilmez. Kamu çözümü Burp Suite Professional ve Collaborator kullanır. Araç/lisans ortamı bu görevde kurulmadı; etkileşim, polling veya giriş işlemi yapılmadı.

İlgili dersler: [PF07 - SQL Veritabanında Yapı Değer ve Yetkiyi Ayırmak](../temeller/ps-pf07.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md) · [PF03 - Cookie Oturum Kimlik ve Yetkiyi Birbirinden Ayırmak](../temeller/ps-pf03.md)

## Kaynak okuma sınırı

Kart, varsa Note/Hint ve yazılı Solution gövdesi okundu; kod ve gizli değer blokları redakte edildi. Kavramsal akış kaynak çözümünün gerekçesidir; kontrol, savunma ve alıştırma editoryal öğretim ekidir. Note ve Hint okundu; bağlı cheat sheet açılmadı. Kaynakta görülen veri aktarım içeriği ve hesap değerleri saklanmadı. Kamu lab sayfasının Solution başlığı okundu. Bağlı community medya (3) açılmadı; promosyon (1) öğretim kanıtına katılmadı. Canlı lab, login, Burp, tarama, exploit teslimi, payload gönderimi veya kullanıcı hesabında değişiklik yapılmadı. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/sql-injection/blind/lab-out-of-band-data-exfiltration)
