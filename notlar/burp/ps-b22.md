---
id: ps-b22
title: Session tracer ile yanlış hesabı ve yanlış sırayı bulmak
tur: ders
seviye: orta
on_kosullar:
- B18
- B19
- B21
- B09
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/settings/sessions
- https://portswigger.net/burp/documentation/desktop/tools/logger
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı
edition: Community / Professional
kaynak_notundaki_gecmis_dogrulama: açıklama amaçlı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [B18](ps-b18.md), [B19](ps-b19.md), [B21](ps-b21.md), [B09](ps-b09.md)

**Seviye:** orta  
**Edition:** Community / Professional  
**Ürün sürümü:** Belge kontrolü 2026-10-30; kurulu ürün sürümü doğrulanmadı  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** açıklama amaçlı  

# Session tracer ile yanlış hesabı ve yanlış sırayı bulmak

## Hedef

[B21 - Session validity ve güvenilir oturum yenileme](ps-b21.md) ve [B09 - Logger ile araç trafiği ve kayıt sınırını doğrulamak](ps-b09.md) ardından rule konfigürasyonunu gerçek yürütme iziyle karşılaştırmayı öğren. Kaynak Community/Professional etiketlidir. Aşağıdaki iz Burp'ten alınmış çıktı değil, bu ders için oluşturulmuş sentetik tablodur.

## Tracer neyi gösterir

Session handling tracer en az bir rule uygulanmış istekleri, eylem sırasını ve her adımda yapılan değişikliği gösterir. İşlem ve saklama yükü getirir; teşhis sırasında kullanılması önerilir. [Sessions tracer](https://portswigger.net/burp/documentation/desktop/settings/sessions#session-handling-tracer). Boş tracer bütün ağ trafiğinin yokluğu değildir; hiç rule uygulanmamış olabilir.

Logger gönderilmiş HTTP bağlamını, tracer session dönüşüm adımlarını anlamaya yardım eder. Kayıtların farklı soruları cevaplaması nedeniyle tek ekranı bütün sistemin kanıtı yapma. Scanner issue içindeki temel mesaj ile session handler sonrasındaki istek de aynı temsil olmayabilir; yeniden üretimde tool scope ve güncel state eşdeğer olmalıdır.

## Sentetik hata izi

| Adım | İstek bağlamı | Görünen değişiklik |
|---|---|---|
| 0 Taslak | session=S_A, csrf=T_A | A adına test planlandı |
| 1 Jar eylemi | session=S_B, csrf=T_A | Cookie B'ye döndü |
| 2 Macro | session=S_B, csrf=T_B | B bağlamında yeni token alındı |
| 3 Asıl istek | session=S_B, csrf=T_B | Geçerli B isteği gönderildi |

Sonuç 200 olabilir ve bütün teknik adımlar başarılı görünebilir. Hata, hedeflenen A bağlamının ilk adımda kaybolmasıdır. “Token yenileme başarılı” ile “yetkilendirme deneyi doğru” aynı sonuç değildir. [B18 - Cookie jar ile hesap ve oturum bağlamını korumak](ps-b18.md) bu karşıörneğin cookie modelini açıklar.

## Ters sıra karşıörneği

Macro önce A için T_A2 alsın, jar sonra B cookie'si eklesin. Bu defa final `session=S_B, csrf=T_A2` olur ve sunucu reddedebilir. Ret, hedef payload'ın etkisiz olduğunu kanıtlamaz; yanlış token-session çifti deneyin ön koşulunu bozmuştur. İki iz arasındaki fark eylem sırasıdır. Doğru teşhis bu farkı tek bir değişken olarak inceler.

## İzden düzeltmeye

Önce rule açıklamasını değil uygulanan gerçek eylemleri oku. Her adım için “beklenen hesap, değişen alan, kaynak yanıt, devam/dur” kaydı tut. Sonra yalnız bozan scope/sıra/field seçimini düzeltmeyi planla. Aynı sentetik başlangıç state ile tekrar kontrol edilmeden başka payload'a geçme. Düzeltme, uygulama güvenlik açığını onarmak değil test düzeninin doğruluğunu geri kazandırmaktır.

Pozitif kontrol beklenen rule'un dar hedefte görünmesi; negatif kontrol diğer araç/URL'de görünmemesidir. Tracer yükü zamanlama deneyini etkileyebilir; oturum teşhisiyle hassas süre ölçümünü aynı koşul sanma. Kanıtı tamamlayınca teşhis için açılan kayıt ve hassas verinin yaşam döngüsü değerlendirilir.

## Eksik izin yorumu

Bir istek Repeater'da başarılı, Scanner'da başarısızsa aynı rule uygulanmış mı, son mesaj mı base request mi gösteriliyor, scan oturumunu kim yönetiyor sorularını sor. Kaynağın otomatik oturum istisnaları nedeniyle bütün araçlarda aynı davranış beklenmez. Bu açıklama bir scanner bulgusunu otomatik reddetmez; yeniden üretimin ön koşullarını belirler.

<details><summary>Alıştırmalar ve çözümler</summary>

1. Tracer boş, Logger dolu. Çelişki mi? Hayır, o isteklere session rule uygulanmamış olabilir.
2. Tabloda ilk yanlış adım hangisi? Planlanan A kimliğinin B'ye döndüğü jar eylemi; son 200 bu hatayı kapatmaz.
3. Düzeltme sonrası kanıtı yaz: taslak A, rule sonrası A, token A için, negatif B nesnesi reddediliyor. Yalnız token tazelenmesini göstermek yeterli değildir.

</details>


## Kaynak ve doğrulama kaydı

Bu ders 30 Ekim 2026 tarihinde okunan kamu belgelerinden özgün olarak hazırlanmıştır. Senaryolar ve temsilî mesajlar öğretim tasarımıdır; Burp içinde çalıştırılmış sonuç değildir. Yerel Burp sürümü, lisans ve kullanıcının öğrenme durumu doğrulanmadı.

- [Sessions settings](https://portswigger.net/burp/documentation/desktop/settings/sessions)
- [Burp Logger](https://portswigger.net/burp/documentation/desktop/tools/logger)

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/settings/sessions)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/tools/logger)
