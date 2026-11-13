---
id: ps-sfb9897dce522
title: Null Origin Güvenini Opaque Belge Bağlamında İncelemek Çözümü
tur: kaynak açıklaması
seviye: apprentice
on_kosullar:
- A17-02
- A17-03
kaynaklar:
- https://portswigger.net/web-security/cors/lab-null-origin-whitelisted-attack
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı; kaynak çözümü okundu, canlı lab
  doğrulanmadı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A17-02](../academy/ps-a17-02.md), [A17-03](../academy/ps-a17-03.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı; kaynak çözümü okundu, canlı lab doğrulanmadı  

# Null Origin Güvenini Opaque Belge Bağlamında İncelemek Çözümü

## Kaynak çözümünün sınırı

[Resmî açıklama ve Solution](https://portswigger.net/web-security/cors/lab-null-origin-whitelisted-attack) okundu. Bu not özgün açıklamadır; gerçek lab HTTP kaydı veya başarılı çözüm kanıtı değildir. [Spoilersız rehbere dön](../lab-rehberleri/ps-lfb9897dce522.md).

## Kaynak akışı

1. Resmî çözüm /accountDetails isteğinde Origin: null gönderince ACAO: null döndüğünü inceler.
2. Lab exploit server'ında sandboxed srcdoc iframe içinde script çalıştırılır; allow-same-origin verilmez. Kaynak örneği allow-scripts, allow-top-navigation ve allow-forms içerir; null origin bağlamı bu iframe koşulundan gelir.
3. Script credential ile lab response'unu okur ve kaynağın çözümünde URL encoding uygulanmış yanıtı aynı tahsisli exploit server'ın loguna taşır. View/Deliver sonrası eğitim aktörünün API key değeri çözüm alanına verilir. Bu adımlar burada uygulanmadı.

## Açıklama parçası

~~~html
<!-- Yalnız opaque origin özelliğini açıklayan küçük parça. -->
<iframe sandbox="allow-scripts" srcdoc="<script>
  console.log(self.origin);
</script>" title="Opaque origin örneği"></iframe>
~~~

Bu parça çalıştırılmadı. LAB_HOST yer tutucudur; yalnız ilgili tahsisli labın URL'si anlamlıdır. Body uzunluğu göstergesi API key kimliğini veya hedeflenen hesabın sonucunu kanıtlamaz. Kaynağın son adımı için gerçek labın kendi koşulu ayrı incelenir. Bu not, hassas yanıtı dış sunucuya gönderen genel amaçlı araç üretmez; örnekler kavram ayrımını gösterir.

## Güven sınırını açıkla

Birden fazla ayrı opaque origin aynı null metniyle temsil edilebilir; bu metne private okuma izni vermek tek geliştirme sayfasını güvenmekten geniştir. Temsilî parça yalnız origin gözlemidir; API çağrısı veya labın tam çözümü değildir. Kaynak çözümünde kullanılan ek navigasyon/form yetenekleri null oluşmasının her biri için zorunlu anahtar diye ezberlenmez.

## Başarısız denemeleri teşhis et

Origin'i normal sayfada JavaScript header'ı olarak elle set etmeye çalışmak browser origin'ini değiştirmez. Sandbox token'larını rastgele eklemek ortamı değiştirebilir; allow-same-origin eklenmesi özellikle ilgili sınırı etkiler. Cookie'lerin cross-site politikası da ayrı koşuldur; yerel iki port deneyi bu lab'ın null/cross-site davranışını doğrulamaz.

Özgün karşı kontrol olarak aynı normal isteğin izinli origin'deki sonucunu sakla. Test varyantında tek koşulu değiştir; önceki hesabın cevabını yeni aktörün sonucu gibi etiketleme. Deney tekrarında kaynak ve response sahibi aynı kalmalıdır. Browser console hatasını, server ret yanıtını ve network ulaşım hatasını aynı durum sayma.

## Kök düzeltme ve yeniden test

Private veri için null'a genel güven verme. Yerel geliştirme ihtiyacını ayrı origin, ortam ve sentetik veriyle çöz; server authorization'ını sürdür. Retestte dar izinli frontend çalışırken opaque bağlamın private response okumaması beklenir.

## Alıştırmanın gerekçeli cevabı

Hayır. Aynı serialization metni, aynı uygulama sahipliğini veya güvenilir kimliği kanıtlamaz.

[Yerel gönderme ve okuma deneyi](../academy/ps-a17-02.md) · [Origin politikası ve güven zinciri](../academy/ps-a17-03.md)

**Durum:** Kaynak temelli çözüm hazırlandı; canlı lab ve kullanıcı hesap ilerlemesi doğrulanmadı. Hiçbir lab credential veya API key değeri saklanmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/cors/lab-null-origin-whitelisted-attack)
