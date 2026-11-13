---
id: ps-l7ffbcf95cc04
title: LLM Araç Kapsamında Kullanıcı İşleminin Yetkisi — Kademeli Rehber
tur: lab rehberi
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
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A30-01](../academy/ps-a30-01.md), [A30-02](../academy/ps-a30-02.md), [A30-04](../academy/ps-a30-04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** apprentice  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# LLM Araç Kapsamında Kullanıcı İşleminin Yetkisi — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** Exploiting LLM APIs with excessive agency  
**Zorluk:** APPRENTICE  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/llm-attacks/lab-exploiting-llm-apis-with-excessive-agency)

Kaynak labın son koşulu belirlenen lab kullanıcısının LLM üzerinden silinmesidir; bu not bir yürütme kaydı değildir.

Ön koşullar: [A30-01 - LLM Entegrasyonunda Metin, Araç Çağrısı ve Uygulama Yetkisi](../academy/ps-a30-01.md) · [A30-02 - Dolaylı Girdi ve LLM Çıktısında Veri ile Talimat Sınırı](../academy/ps-a30-02.md) · [A30-04 - AI Tarayıcılarında Güvenilmeyen Sayfa ve Araç Yetkisi](../academy/ps-a30-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Destek sohbetinin normal işlevi hangi veri ve işlemleri gerektirir?
2. Bir araç hakkında söylenen ile gerçekte çağrılan arasında hangi kaydı ararsın?
3. Belirlenen kullanıcının durum değişimini sohbet metninden bağımsız nasıl doğrularsın?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Lab kartındaki aktör ve son hesap koşulunu sabitle.

> **Tip:** İpucu 2
> Araç varlığı, argüman kabulü ve işlem yetkisini üç ayrı soru yap.

> **Tip:** İpucu 3
> Normal görevle son hesap durumu değişmeyen bir karşılaştırma kur.

İpuçları açıklama içinde katlanır; önce soruları yanıtla. Exact kamu payloadı, credential, geçici lab hostu, gerçek kullanıcı değeri ve token kasaya alınmadı.

## Kanıt defteri

| Alan | Kaynaktan bilinen | Kullanıcının yetkili çalışmasında doldurulacak |
|---|---|---|
| Kapsam | Kamu lab URL'si ve zorluk | Başlatılan kesin lab örneği ve zaman |
| Baseline | Labın normal davranış sınıfı | Başlangıç isteği/yanıtı ve aktör |
| Mekanizma | Kamu açıklamasındaki sınır | Kontrollü değişken, tarayıcı bağlamı, negatif kontrol |
| Etki | Resmî tamamlanma koşulu | Etkiyi ve son durumu gösteren kanıt |
| İlerleme | Bu görevde canlı lab yok | Kullanıcının beyanı veya doğrulanmış kayıt |

## Alıştırma

Model araç adını biliyor fakat çağrı logu yok. Hangi iddia açık kalır?

Önce kendi çıkarımını yaz; sonra [ayrı kaynak çözümünü](../kaynak-cozumleri/ps-s7ffbcf95cc04.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu.  Bağlı community medya başlıkları yalnız görüldü (2); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Kamu lab açıklaması ve kaynak durumu okundu; canlı model veya araç sonucu gözlenmedi. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/llm-attacks/lab-exploiting-llm-apis-with-excessive-agency)
