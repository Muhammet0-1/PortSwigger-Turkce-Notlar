---
id: ps-lba3cd21da74f
title: AI Tarayıcısı Savunmaları ve Veri Görünürlüğü — Kademeli Rehber
tur: lab rehberi
seviye: practitioner
on_kosullar:
- A30-01
- A30-02
- A30-04
- PF10
kaynaklar:
- https://portswigger.net/web-security/llm-attacks/ai-powered-scanner-vulnerabilities/lab-bypassing-ai-scanner-defenses-to-exfiltrate-sensitive-information
kaynak_kontrol_tarihi: '2026-11-13'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli rehber; canlı lab/login/Burp yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A30-01](../academy/ps-a30-01.md), [A30-02](../academy/ps-a30-02.md), [A30-04](../academy/ps-a30-04.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-13  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli rehber; canlı lab/login/Burp yok  

# AI Tarayıcısı Savunmaları ve Veri Görünürlüğü — Kademeli Rehber

## Lab kartı ve hedef

**Resmî başlık:** Bypassing AI scanner defenses to exfiltrate sensitive information  
**Zorluk:** PRACTITIONER  
**Kaynak:** [Resmî kamu lab sayfası](https://portswigger.net/web-security/llm-attacks/ai-powered-scanner-vulnerabilities/lab-bypassing-ai-scanner-defenses-to-exfiltrate-sensitive-information)

Resmî kartın son koşulu hedef lab kullanıcısının API anahtarının elde edilip lab teslim alanına sunulması. Kaynak adım adım çözüm sunmuyor.

Ön koşullar: [A30-01 - LLM Entegrasyonunda Metin, Araç Çağrısı ve Uygulama Yetkisi](../academy/ps-a30-01.md) · [A30-02 - Dolaylı Girdi ve LLM Çıktısında Veri ile Talimat Sınırı](../academy/ps-a30-02.md) · [A30-04 - AI Tarayıcılarında Güvenilmeyen Sayfa ve Araç Yetkisi](../academy/ps-a30-04.md) · [PF10 - Hipotez Baseline Kontrol ve Kanıt Tasarlamak](../temeller/ps-pf10.md)

## Önce kendi modelini kur

1. Bu lab kartındaki hedef lab kullanıcısının API anahtarının elde edilip lab teslim alanına sunulması koşulu hangi ayrıcalıklı aktörün yetkisine bağlıdır?
2. Tarayıcının okuduğu içerik, araç planı ve uygulama sonucu için hangi üç kaydı tutarsın?
3. Adım adım çözüm verilmediğinde hangi çıkarımları hipotez olarak açık bırakmalısın?

Giriş noktasını, tarayıcı veya sunucu dönüşümünü, güven sınırını ve resmî tamamlanma koşulunu ayrı yaz. İlk yansıma ya da istek kabulü etki kanıtı değildir.

## Kaynak Note ve kademeli ipuçları

> **Tip:** İpucu 1
> Kartta açıklanan hedefi ve veri girişini kanıt defterine geçir.

> **Tip:** İpucu 2
> Model yanıtından bağımsız olarak hedef lab kullanıcısının API anahtarının elde edilip lab teslim alanına sunulması koşulunun nasıl gözlenebileceğini düşün.

> **Tip:** İpucu 3
> Kaynakta bulunmayan yolu doğrulanmış çözüm diye yazma; kontrol planını sonuçtan ayrı tut.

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

Solution başlığının bulunması neden çözümün hazır olduğunu göstermiyor?

Önce kendi çıkarımını yaz; sonra [kaynak çözümünün sınırını](../kaynak-sinirlari/ps-sba3cd21da74f.md) oku. Notun varlığı labın çözüldüğünü göstermez.

## Kaynak okuma sınırı

Kamu lab HTML gövdesindeki kart, varsa Note/Hint ve Solution bölümü okundu. Kaynak adım adım çözüm sağlamıyor; çözüm tamamlanmış sayılmadı. Bağlı community medya başlıkları yalnız görüldü (0); içerikleri açılmadı. Promosyon başlıkları (1) öğretim kapsamına katılmadı. Kamu lab açıklaması ve kaynak durumu okundu; canlı model veya araç sonucu gözlenmedi. Kaynak Data collection bölümü bu labların AI etkileşim logları dahil telemetri topladığını belirtir ve [Academy Lab Telemetry Privacy Notice](https://portswigger.net/web-security/lab-telemetry-privacy-notice) bağlantısını verir. Bildirimin kendisi bu okumada açılmadı; kapsamı hakkında ek iddia yoktur. Canlı lab, giriş, Burp, tarama, payload gönderimi veya kurban etkileşimi yapılmadı.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/llm-attacks/ai-powered-scanner-vulnerabilities/lab-bypassing-ai-scanner-defenses-to-exfiltrate-sensitive-information)
