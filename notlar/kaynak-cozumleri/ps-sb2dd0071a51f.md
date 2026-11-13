---
id: ps-sb2dd0071a51f
title: İç API Query Birleştirmesinde SSPP Zincirini Kanıtlamak Çözümü
tur: kaynak açıklaması
seviye: practitioner
on_kosullar:
- A13-04
kaynaklar:
- https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-query-string
kaynak_kontrol_tarihi: '2026-11-07'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: kaynak temelli çözüm; canlı API/login/Burp/lab
  yok
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [A13-04](../academy/ps-a13-04.md)

**Seviye:** practitioner  
**Kaynak kontrol tarihi:** 2026-11-07  
**Kaynak notundaki geçmiş doğrulama:** kaynak temelli çözüm; canlı API/login/Burp/lab yok  

# İç API Query Birleştirmesinde SSPP Zincirini Kanıtlamak Çözümü

## Kaynak çözümü ile gerçek sonucu ayır

[Resmî kamu lab sayfası](https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-query-string) kaynaktır. Lab açıklaması, Required knowledge, Solution ve varsa alt çözüm başlıkları okundu; canlı lab başlatılmadı. Exact route, payload, credential, kullanıcı, ürün/değer ve geçici token saklanmadı.

## Mekanizma ve korunacak ilişki

Dış username stringi iç query'ye encode edilmeden eklenirse yeni parametre veya fragment oluşturabilir; alan seçimi hassas değeri response'a taşıyabilir.

## Kamu çözümünün açıklamalı akışı

1. Recovery isteğiyle baseline kurulur.
2. Invalid kullanıcı ve zararsız ek parametre response sınıfları ayrılır.
3. Kesme sinyali zorunlu iç alanı gösterir.
4. Geçerli alan adayları bulunur.
5. LAB_PRIVATE_VALUE normal recovery akışında yeni parola kurmak için tüketilir; LAB_ADMIN oturumu açılır; admin panelinde LAB_TARGET_OBJECT üzerindeki son işlem ve lab tamamlanma markerı ayrı doğrulanır.

Bu akış kaynak mekanizmasını öğretir; çalıştırılmış request veya kullanıcı işlemi değildir.

## Pozitif kontrol ret kontrolü ve alternatifler

Unknown user, unknown field, geçerli public field, yanlış gizli değer ve final-state ayrı kontrollerdir; hata metni tek başına iç URL kanıtı değildir.

Discovery, parser davranışı, authentication, authorization ve final-state ayrı kanıtlardır.

## Düzeltme ve tekrar sınama

İç query'yi URL builder ile kur; değerleri bileşen bağlamında encode et; field allowlisti ve iç API authz uygula; recovery değerini tek kullanımlık ve hesaba bağlı tut.

Normal API işlevi korunurken yetkisiz method, alan, nesne ve sürüm fail-closed reddedilmelidir.

## Alıştırmanın gerekçeli cevabı

| Satır | İç request hipotezi | Beklenen gözlem | Sınır |
|---|---|---|---|
| Baseline | LAB_USER + varsayılan field | Normal recovery markerı | Normal akış |
| Invalid-param | Ek LAB_UNKNOWN alan | Unsupported marker | İç parser adayı |
| Truncation | Varsayılan alan kesilir | Missing-field markerı | Encoding/fragment hipotezi |
| Valid-field | LAB_PUBLIC_FIELD seçilir | Baseline ile uyumlu | Alan adı, secret değil |
| Recovery-consumption | LAB_PRIVATE_VALUE normal akışta bir kez kullanılır | LAB_ADMIN için yeni oturum açılabilir | Değeri görmek authentication değildir |
| Final-effect | LAB_ADMIN oturumu → admin paneli → LAB_TARGET_OBJECT son işlemi | Lab tamamlanma markerı değişir | Bu görev işlemi çalıştırmadı |

Eşlenik retler olmadan bu satırlar birbirine yükseltilmez. Recovery değerini görmek, LAB_ADMIN oturumu ve LAB_TARGET_OBJECT üzerindeki resmî son işlem doğrulanmadan lab tamamlanma kanıtı değildir.

## Tamamlanma ve araç koşulu

Dış parametrenin iç query'ye nasıl katıldığını, alan seçimini ve son güvenlik etkisini ayrı kapılarla modellemek.

Kaynak Repeater, Intruder ve normal recovery akışını kullanır; burada token çıkarımı, login veya silme yoktur.

İlgili dersler: [A13-04 - SSPP Query Birleştirme ve Çift Parametre Semantiği](../academy/ps-a13-04.md)

## Medya ve promosyon okuma sınırı

**Durum:** Kaynak temelli çözüm hazırlandı. Canlı lab, login, Burp, Intruder/Scanner, silme, fiyat/checkout, reset, tarama veya payload yoktur. Kullanıcı öğrenmesi ve Academy hesabı bilinmiyor. 3 community medya başlığı açılmadı; 1 promosyon kapsam dışıdır.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/api-testing/server-side-parameter-pollution/lab-exploiting-server-side-parameter-pollution-in-query-string)
