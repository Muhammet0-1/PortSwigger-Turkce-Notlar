---
id: ps-e06
title: BCheck dilinde akış kapsamı ve rapor durmasını modellemek
tur: ders
seviye: orta
on_kosullar:
- E02
- B25
- PF10
kaynaklar:
- https://portswigger.net/burp/documentation/scanner/bchecks
- https://portswigger.net/burp/documentation/scanner/bchecks/bcheck-definition-reference
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; Montoya API referansı 2026.7
edition: Professional / DAST
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [E02](ps-e02.md), [B25](../burp/ps-b25.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Edition:** Professional / DAST  
**Ürün sürümü:** Belge kontrolü 2026-10-30; Montoya API referansı 2026.7  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# BCheck dilinde akış kapsamı ve rapor durmasını modellemek

## Hedef

[E02 - Bambda BCheck Java check ve extension arasında seçim yapmak](ps-e02.md) ve [B25 - Insertion point ile doğru veri katmanını sınamak](../burp/ps-b25.md) sonrasında BCheck'in tanım dilini Java script veya genel amaçlı programla karıştırmadan okuyabil. BChecks Professional/DAST Scanner'a bağlanır. Bu derste runnable `.bcheck` üretilmedi; parser veya Burp doğrulaması yapılmamış sözdizimi taslakları çalıştı diye gösterilmiyor.

## Dosya yapısının değişmezleri

BCheck düz metin `.bcheck` dosyasıdır. Güncel referans dil sürümünü `v2-beta` gösterir. Metadata başta, tam bir `given ... then` bloğu zorunludur; define/run-for-each varsa metadata sonrasında, given bloğundan önce gelir. [BCheck definitions](https://portswigger.net/burp/documentation/scanner/bchecks) ve [definition reference](https://portswigger.net/burp/documentation/scanner/bchecks/bcheck-definition-reference#bcheck-structure).

Özgün şematik okuma sırası: kimlik → tekrar değişkeni → yerel değerler → çalıştırma bağlamı → koşul → rapor. Bu dilin sürüm alanı ürün sürümü değildir; Montoya 2026.7 ile `v2-beta` aynı numaralandırma sistemi olmaz.

## Çalışma sayısını giriş kapsamı belirler

`given response`, `request`, `host`, `path` ve insertion point seçenekleri farklı tetiklenme kapsamıdır. `send request` response bağlamında kullanılamaz; `send payload` insertion point içindir. [Control flow ve actions](https://portswigger.net/burp/documentation/scanner/bchecks/bcheck-definition-reference).

Özgün fixture'da tek host, iki path ve her birinde üç girdi alanı olsun. Host düzeyi gözlem ile her insertion point'te çalışma aynı tekrar maliyetine sahip değildir. Ancak gerçek Scanner'ın deduplication ve seçili ayarları da etkileyebileceğinden bu basit çarpım gerçek trafik sayısı tahmini olarak sunulmaz. “Her parametreye aynı header kontrolü” tasarımı gereksiz tekrar üretebilir.

## Rapor vermek akışı durdurabilir

`report issue` BCheck'i bitirir; `report issue and continue` devam eder. `base`, `latest` ve isim verilmiş request/response çiftleri ayrı referanslardır. [Actions ve reserved variables](https://portswigger.net/burp/documentation/scanner/bchecks/bcheck-definition-reference#actions).

Özgün mantık örneğinde önce P koşulunda düşük öncelikli gözlem, sonra Q koşulunda başka gözlem isteniyor. P doğruyken durduran rapor kullanılırsa Q hiç değerlendirilmez. Bu “Q yok” sonucu değil, Q'ya ulaşılmadığı sonucudur. Birleştirme kararı iş ihtiyacına göre verilir; her durumda continue kullanmak da tek doğru tasarım değildir.

| P | Q | Durduran ilk rapor | Devam eden ilk rapor |
|---|---|---|---|
| Yanlış | Doğru | Q değerlendirilir | Q değerlendirilir |
| Doğru | Doğru | Yalnız P | P ve sonra Q |
| Yanlış | Yanlış | Rapor yok | Rapor yok |

## Koşul ile kanıt aynı şey değildir

`A or B and C` ile `(A or B) and C` farklıdır. Issue alanlarının sırası referansta tanımlıdır; aynı isimli aynı BCheck issue'ları normal consolidation kurallarına tabi olabilir. [Conditionals ve consolidation](https://portswigger.net/burp/documentation/scanner/bchecks/bcheck-definition-reference). Ürün gruplaması bir olayı bağımsız kez doğruladığımız anlamına gelmez.

Özgün pasif gözlem tasarımında `X-Training-Flag` header'ı aranıyor olsun. Gövdede aynı metnin geçmesi header varlığı değildir. Sırf marker bulunması bir zafiyet veya yüksek severity gerekçesi de değildir; bu bir eğitim sözleşmesi gözlemidir. Negatif fixture gövdede marker içerip header'da içermediğinde yanlış kapsamlı aramayı yakalar.

<details><summary>Üç alıştırma ve çözümü</summary>

1. P raporlandı, Q raporlanmadı. Q yanlış mı? Durduran report kullanıldıysa Q hiç çalışmamış olabilir.
2. A doğru, B/C yanlış. İki koşulun sonucu? `A or B and C` doğru; `(A or B) and C` yanlış.
3. Marker header'da, yalnız body'de ve hiç yok olmak üzere üç fixture yaz. Beklenti yalnız ilkinde header gözlemi; hiçbiri otomatik güvenlik etkisi değildir.

</details>


## Kaynak ve doğrulama

30 Ekim 2026 kamu belgelerine dayalı özgün anlatım. Burp içinde import, script çalıştırma veya extension yükleme yapılmadı. Bu notun örnekleri açıklama amaçlıdır; AP07 yerel Java testlerinin sınırı ayrıca yazılıdır. Kullanıcının ürün sürümü, lisansı ve öğrenme durumu bilinmiyor.

- [BCheck definitions](https://portswigger.net/burp/documentation/scanner/bchecks)
- [BCheck definition reference](https://portswigger.net/burp/documentation/scanner/bchecks/bcheck-definition-reference)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/scanner/bchecks)
- [portswigger.net](https://portswigger.net/burp/documentation/scanner/bchecks/bcheck-definition-reference)
