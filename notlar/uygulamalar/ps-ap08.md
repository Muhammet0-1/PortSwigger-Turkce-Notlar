---
id: ps-ap08
title: Yerel Lab için Pasif Custom Scan Check
tur: uygulama
seviye: orta
on_kosullar:
- E07
- E08
- B29
kaynaklar:
- https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/creating/passive-worked-example
- https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/creating
- https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/testing
- https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/scanner/scancheck/PassiveScanCheck.html
- https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/scanner/Scanner.html
- https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/scanner/audit/issues/AuditIssue.html
- https://central.sonatype.com/artifact/net.portswigger.burp.extensions/montoya-api/2026.7
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Montoya 2026.7; Java release21; JDK27.0.1.0.3
edition: Burp Suite Professional Scanner API hedefi; hostta denenmedi
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [E07](../genisletme/ps-e07.md), [E08](../genisletme/ps-e08.md), [B29](../burp/ps-b29.md)

**Seviye:** orta  
**Edition:** Burp Suite Professional Scanner API hedefi; hostta denenmedi  
**Ürün sürümü:** Montoya 2026.7; Java release21; JDK27.0.1.0.3  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı  

# Yerel Lab için Pasif Custom Scan Check

## Amaç ve ön koşul

AP08, süreç içindeki yerel lab yanıtlarını inceleyen gerçek bir Montoya `PassiveScanCheck` uygulamasıdır. Yalnız `http://127.0.0.1:<port>/ap08/` ham URL alanında, response header'ında tek bir `X-LordMs-Lab-Debug: enabled` gözlemini raporlar. Bir web sunucusu başlatılmaz; lab `LocalLab.respond()` fonksiyonudur. Ön koşullar [E07 - Java custom check için pasif sözleşme ve kanıt modeli](../genisletme/ps-e07.md), [E08 - Derleme fake test ve Burp çalışma doğrulamasını ayırmak](../genisletme/ps-e08.md) ve [B29 - Scanner bulgusunu confidence ve karşı kontrollerle değerlendirmek](../burp/ps-b29.md) notlarıdır.

Bu uygulamanın konusu genel debug açığı keşfi değildir. Eğitim header'ının varlığı hakkında **INFORMATION/CERTAIN** raporu üretir; CERTAIN yalnız dar gözlemin kesinliğini anlatır, hassas veri sızıntısı veya yetki aşımı etkisi iddia etmez. Body'nin aynı metni içermesi header gözlemi sayılmaz.

## Hangi genişletme yolu kullanılıyor

Proje Java ile derlenen tam extension içinde pasif check kaydeder. `.bcheck` dosyası veya Bambda library scripti değildir. BCheck/Java script editörünün Validate düğmesi ayrı bir ürün doğrulamasıdır; burada kendi sınırlı parser'ımızı gerçek Burp parser'ı gibi sunmuyoruz. [Custom check seçenekleri](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/creating).

`LabCheckExtension` güncel `registerPassiveScanCheck(check, PER_REQUEST)` API'sini kullanır. `registerScanCheck` eski API'sine başvurulmaz. Scanner arayüzü Professional olarak belgelenmiştir. [Scanner JavaDoc](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/scanner/Scanner.html). DAST veya Community çalışma uyumluluğu bu uygulama için doğrulanmadı.

## Lab sözleşmesi ve düzeltme

`LocalLab` sabit senaryo adı alır, response varlığı/header/body nesnesi üretir. `debug` senaryosu eğitim debug header'ını döndürür; `fixed` aynı öğretim gövdesini korur fakat debug header'ını kaldırır. Fixture dosyasındaki beklenen kararlar, detector kodundan hesaplanmadan elle tanımlanmıştır.

| Senaryo | Beklenen karar | Issue |
|---|---|---|
| debug | DEBUG_ENABLED | 1 |
| fixed | ABSENT | 0 |
| body-only | ABSENT | 0 |
| missing | NO_RESPONSE | 0 |
| duplicate | AMBIGUOUS | 0 |
| mixed-case + SP/HTAB | DEBUG_ENABLED | 1 |
| disabled / blank / value-case | DIFFERENT_VALUE | 0 |

Header adı karşılaştırması harf büyüklüğünden bağımsızdır; değer bu lab sözleşmesinde tam `enabled` olmalıdır. SP/HTAB dışında Unicode boşlukları sessizce temizlenmez. Duplicate alanlarda hangi değerin tüketileceği varsayılmaz. “Issue yok” sonucu response yokluğu veya boyut limiti nedeniyle de oluşabilir; düzeltme kanıtı için fixed fixture'ın **ABSENT** kararı ayrıca kontrol edilir.

## Sınırlar ve kaynak kullanımı

Karar fonksiyonu en çok 128 header, ad başına 128 ve değer başına 4096 karakter inceler. URL en çok 2048 karakter, açık port 1–65535 ve literal `127.0.0.1` ister; userinfo ve fragment kabul etmez. Bu kurallar network yetkilendirme motoru değildir; check yeni trafik göndermez. Ham path prefix kontrolü sunucunun canonical path normalleştirmesini taklit etmez.

`doCheck` yalnız verilen request/response nesnesini inceler; body okumaz ve HTTP API'si almaz. Yanıt yokluğunda temiz boş sonuç döner. Bu yaklaşım resmî [pasif check örneği](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/creating/passive-worked-example#step-1-make-sure-there-s-a-response) ve [PassiveScanCheck sözleşmesi](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/scanner/scancheck/PassiveScanCheck.html) ile uyumludur; kod ve lab bize aittir.

## Kanıt taşıma ve birleştirme

Issue URL'si base request'ten alınır, kanıt olarak aynı request/response çifti aktarılır. Açıklama sabit metindir; header değeri veya body HTML raporuna eklenmez. [AuditIssue](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/scanner/audit/issues/AuditIssue.html). Aynı ad, URL ve açıklama tekrarında KEEP_EXISTING; farklı bağlamda KEEP_BOTH seçilir. Birleştirme yeni doğrulama yapmaz, yalnız tekrar görünümünü düzenler.

Ürün static factory'leri Burp dışında gerçek host olmadan çalıştırılmadı. `IssueFactory` bu bağı tek sınırda tutar: üretim sürümü gerçek Montoya fabrikalarını çağırır, test sürümü verilen Spec ve kanıtı kaydeder. Böylece testler kararın doğru metadata ile iletildiğini sınar; gerçek Burp issue render davranışını sınadığını iddia etmez.

## Çalıştırma ve doğrulama kaydı

Tam çalışma kılavuzu (bu derleme dışında) içindeki komut bütün kaynakları `javac --release 21 -Xlint:all -Werror` ile gerçek Montoya API **2026.7** karşısında derler. Mevcut JDK **27.0.1.0.3**; JAR class major **65**. API JAR'ı kasaya veya extension paketine kopyalanmaz, AP07'de sabitlenen çalışma cache'i kullanılır. Lisans adı POM'da **Burp Suite Professional Licence Agreement**; hukuki yorum yapılmadı.

Son yerel sonuç: **81 assertion PASS**, yaklaşık **1,175 saniye**. Karar, fixture, sınır, rapor metadata'sı, evidence identity, consolidation ve gerçek interface'e bağlı fake Scanner kaydı sınandı. Socket/ağ, Burp yükleme ve gerçek Scanner scan'i yok. Custom-check editöründe Run test de yapılmadı; [resmî test akışı](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/testing) ayrı doğrulama aşaması olarak kalır.

## Çözümlü uygulama görevleri

<details><summary>Üç alıştırma ve gerekçeli çözüm</summary>

1. `body-only` fixture'ını issue üretecek biçimde değiştiren substring yaklaşımı neden yanlış? Header gözlemi yerine bütün mesaj aramıştır. Mevcut test bunu negatif kontrolle yakalar.
2. Duplicate header'da ilk değeri kabul etmek önerildi. Sözleşme ne der? AMBIGUOUS; uygulamanın tüketim kuralı bilinmeden tek değer varsayılmaz. Boş issue, güvenli yapılandırma kanıtı değildir.
3. Düzeltmenin regresyon çiftini yaz: debug bir issue, fixed sıfır issue ve ABSENT kararı. Aynı body'yi korumak, farkın header düzeltmesinden geldiğini modelde ayırır; gerçek hedefte ek iş etkileri ayrıca incelenir.

</details>

## Pasif adaptörün tam kaynağı


```java
package lordms.labcheck;

import burp.api.montoya.http.message.HttpRequestResponse;
import burp.api.montoya.scanner.AuditResult;
import burp.api.montoya.scanner.ConsolidationAction;
import burp.api.montoya.scanner.scancheck.PassiveScanCheck;
import burp.api.montoya.scanner.audit.issues.AuditIssue;
import burp.api.montoya.scanner.audit.issues.AuditIssueSeverity;
import burp.api.montoya.scanner.audit.issues.AuditIssueConfidence;
import java.util.ArrayList;
import java.util.Objects;

/** Verilmiş mesajı inceler; MontoyaApi veya HTTP gönderme nesnesi almaz. */
public final class LabDebugCheck implements PassiveScanCheck {
    public static final String TITLE="AP08 yerel lab debug header gözlemi";
    public static final String DETAIL="Yerel lab yanıtında X-LordMs-Lab-Debug alanı tek kez ve enabled değeriyle bulundu. "
        + "Bu gözlem tek başına hassas veri sızıntısı veya başka bir güvenlik etkisini kanıtlamaz.";
    private final IssueFactory factory;
    public LabDebugCheck() { this(IssueFactory.montoya()); }
    public LabDebugCheck(IssueFactory factory) { this.factory=Objects.requireNonNull(factory); }
    @Override public String checkName() { return TITLE; }
    @Override public AuditResult doCheck(HttpRequestResponse pair) {
        if(pair==null || pair.request()==null)return factory.empty();
        String url=pair.request().url();
        if(!DebugHeaderRule.inLab(url) || !pair.hasResponse())return factory.empty();
        var response=pair.response();
        if(response==null)return factory.empty();
        var raw=response.headers();
        if(raw==null || raw.size()>DebugHeaderRule.MAX_HEADERS)return factory.empty();
        var headers=new ArrayList<DebugHeaderRule.Header>(raw.size());
        for(var h:raw) {
            if(h==null || h.name()==null || h.value()==null)return factory.empty();
            headers.add(new DebugHeaderRule.Header(h.name(),h.value()));
        }
        var decision=DebugHeaderRule.evaluate(url,true,headers);
        if(decision!=DebugHeaderRule.Decision.DEBUG_ENABLED)return factory.empty();
        var spec=new IssueFactory.Spec(TITLE,DETAIL,"Lab debug yapılandırmasını kapatın; aynı yanıt fixture'ını yeniden sınayın.",
            url,AuditIssueSeverity.INFORMATION,AuditIssueConfidence.CERTAIN);
        return factory.issue(spec,pair);
    }
    @Override public ConsolidationAction consolidateIssues(AuditIssue previous,AuditIssue next) {
        return Objects.equals(previous.name(),next.name()) && Objects.equals(previous.baseUrl(),next.baseUrl())
            && Objects.equals(previous.detail(),next.detail()) ? ConsolidationAction.KEEP_EXISTING : ConsolidationAction.KEEP_BOTH;
    }
}
```

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/creating/passive-worked-example)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/creating)
- [portswigger.net](https://portswigger.net/burp/documentation/desktop/extend-burp/custom-scan-checks/testing)
- [portswigger.github.io](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/scanner/scancheck/PassiveScanCheck.html)
- [portswigger.github.io](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/scanner/Scanner.html)
- [portswigger.github.io](https://portswigger.github.io/burp-extensions-montoya-api/javadoc/burp/api/montoya/scanner/audit/issues/AuditIssue.html)
- [central.sonatype.com](https://central.sonatype.com/artifact/net.portswigger.burp.extensions/montoya-api/2026.7)
