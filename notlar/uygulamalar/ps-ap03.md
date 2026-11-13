---
id: ps-ap03
title: MFA ve Revizyona Bağlı Onay için Yerel Durum Makineleri
tur: uygulama
seviye: orta
on_kosullar:
- PF03
- PF10
- PF11
kaynaklar:
- https://portswigger.net/web-security/authentication
- https://portswigger.net/web-security/logic-flaws
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: Python 3.14.8; özgün yerel model
edition: null
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md), [PF11](../temeller/ps-pf11.md)

**Seviye:** orta  
**Ürün sürümü:** Python 3.14.8; özgün yerel model  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı  

# MFA ve Revizyona Bağlı Onay için Yerel Durum Makineleri

## Problem ve öğrenme hedefi

Birinci faktörün doğrulandığını bilmek, bir iş belgesini onaylama yetkisi değildir. Onay verilmiş olması da belgenin daha sonra değiştirilmiş sürümünü kapsamaz. Bu uygulama iki ayrı durum makinesini birleştirir: aktöre bağlı oturumun kullanım koşulları ve revizyona bağlı belge iş akışı. Öğrenme hedefi, “izin var” gibi tek boolean yerine her geçişin ön koşulunu ve değişmezini yazmaktır.

Bu kasa için özgün, ağsız bir Python 3.14.8 modelidir. Parola, gerçek MFA kodu, token, cookie, kriptografi veya kimlik sağlayıcı içermez. Fixture'daki `first_factor_verified` ve `mfa_verified`, güvenilir test sürücüsünün **başarılı doğrulama gerçekleştiği varsayımını** bildiren olaylardır. JSON dosyasını düzenlemek gerçek bir kimlik doğrulamayı geçmek değildir; test senaryosunu değiştirmektir. Port, HTTP istemcisi veya lab oturumu açılmaz.

Önce PF03'te kimlik/yetki ayrımını, PF10'da pozitif ve negatif kontrolü, PF11'de geçiş ve invariant kavramını oku. AP02 nesne erişim kararını gösterir; bu uygulama aynı kararın **zaman, sıra ve revizyon** boyutuna odaklanır. AP06 eşzamanlılık konusunu ayrıca işler.

## Kaynak bağlamı ve modelin tasarım kararları

[Academy authentication](https://portswigger.net/web-security/authentication#what-is-the-difference-between-authentication-and-authorization), kimlik doğrulamanın kimlik iddiasını, yetkilendirmenin ise bir eyleme izin verilip verilmediğini değerlendirdiğini ayırır. Mekanizmanın doğru sırada uygulanmaması da kimlik akışının güvenliğini etkileyebilir. Buradaki simülasyon bu ayrımın uygulama kodundaki karşılığını görünür yapar; kaynağın bütün authentication konularını kapsamaz.

[Academy iş mantığı](https://portswigger.net/web-security/logic-flaws#how-to-prevent-business-logic-vulnerabilities), normal kullanıcı davranışına ilişkin örtük varsayımların riskini ve sunucu durumuna ilişkin varsayımların açık denetimini vurgular. İş kurallarını ve yan etkileri anlaşılır biçimde belgelemek, beklenmeyen akışların ele alınmasına yardım eder. Aşağıdaki salon planı, aktör adları, süreler, ayrık onaylayan politikası, JSON biçimi ve kod tamamen bu ders için tasarlanmıştır; Academy lab çözümü değildir.

## Güven sınırı ve veri akışı

~~~mermaid
flowchart LR
    F["Yerel senaryo JSON'u"] --> H["Güvenilir fixture sürücüsü"]
    H --> A["Oturum geçişi"]
    A --> W["Belge geçişi"]
    W --> S["Dönen yeni snapshot'ı sakla"]
    S --> H
    W --> O["Karar ve durum izi"]
~~~

Sürücü aktörleri, onaylayan kümesini ve zamanı oluşturur. Olaydaki `session` gerçek bir bearer token değil, bu süreçteki sözlüğün anahtarıdır. Model `session.actor == actor` eşleşmesini denetler; `actor` değerinin gerçek kişiye ait olduğunu kanıtlamaz. Gerçek bir sistemde bu bağlam, doğrulanmış ve güvenilir sunucu tarafı kimlik katmanından gelmelidir. İstemci gövdesindeki `role` veya `verified=true` değerini doğrudan buraya taşımak bu sınırı ihlal eder.

`Session` ve `Document`, `frozen=True` dataclass değerleridir. Fonksiyonlar geçmiş nesneyi değiştirmez; yeni değeri sonuçta döndürür. **Her çağrının `result.state` veya `result.session` ve `result.document` değerlerini bir sonraki çağrı için saklamak çağıranın sorumluluğudur.** İptalden önceki authenticated kopya bellekte hâlâ durur. Sonucu atıp bu eski kopyayı kullanmak iptali geçmişe uygulamaz. Kod bunu küresel oturum deposu, revocation listesi veya transaction ile önlemez. `demo.py` sonuçları kendi oturum sözlüğüne ve belge değişkenine hemen yerleştirir; aynı sözleşme testlerde açıkça izlenir.

Bu yüzden immutable nesne “dışarıdan taklit edilemez güvenlik yetkisi” değildir. Uygulama içindeki güvenilir kod doğrudan başka bir `Session` da kurabilir. Dataclass denetimleri biçim ve durum tutarlılığını korur; provenance veya imza doğrulamaz. Tek süreçli modelin sınırı burada biter.

## Oturumun geçiş tablosu

Oturum yaratıldığında `expires_at = now + ttl` hesaplanır. Süre pozitif tam sayı, zaman negatif olmayan tam sayıdır; Python'daki `bool` bir `int` alt türü olsa da bu API `True` değerini zaman olarak reddeder. Birinci faktör ve MFA son kullanma anını uzatmaz. Buradaki zaman birimi fixture'ın soyut tıkıdır.

| Mevcut durum | Olay | Ek koşul | Yeni durum / sonuç |
|---|---|---|---|
| start | first_factor_verified | Aynı aktör, süresi geçmemiş | factor_one |
| factor_one | mfa_verified | Aynı aktör, süresi geçmemiş | authenticated |
| authenticated | use | Aynı aktör, süresi geçmemiş | İzinli; authenticated kalır |
| Her etkin durum | cancel | Aynı aktör, süresi geçmemiş | cancelled |
| Her etkin durum | Her olay | `now >= expires_at` | expired, işlem ret |
| cancelled / expired | Her olay | — | Terminal kalır, ret |
| Diğer sıra | Örneğin start → mfa_verified | — | wrong_order, ret |

Kontrol sırası önemlidir: önce aktör eşleşmesi, sonra saat geri dönüşü, terminal durum, süre ve olay sırası gelir. Yanlış aktörün bildirimi veya `now < last_seen` özgün nesneyi olduğu gibi döndürür. Doğru aktörün beklenmeyen olayı, zamanı ileri alabilir ama fazı ilerletmez. Böylece ret sonucunun tamamı “hiçbir alan değişmez” değildir: `last_seen` ilerleyebilir, süresi dolan oturum `expired` olabilir. **İş belgesi** ret halinde aynı nesne olarak kalır.

Örnek: son kullanma anı 10 olan oturum `now=9` için kullanılabilir, `now=10` için kullanılamaz. Geçerlilik aralığı son sınırı içermez. İptal de terminaldir; tekrar cancel isteği bu modelde başarı değil `cancelled` ret sonucu üretir. Bu açık seçim bir ürün API'sinin evrensel idempotency kuralı değildir. Yeniden oturum açma, ayrı bir yeni oturum oluşturma işlemidir; mevcut terminal nesne canlandırılmaz.

## Belge invariantları ve revizyona bağlı onay

Belgenin sahibi Ayla'dır; Boran güvenilir yapılandırmadaki onaylayan kümesindedir. Ayla düzenler ve gönderir. Boran gönderilmiş revizyonu onaylar. Belge sahibi onaylayan kümesine eklense bile kendi belgesini onaylayamaz; görev ayrılığı bu örneğin yazılı politikasıdır.

| Durum | Zorunlu alan ilişkisi |
|---|---|
| draft | submitted_revision, approved_revision ve approved_by yok |
| submitted | submitted_revision == revision; onay alanları yok |
| approved | submitted_revision == approved_revision == revision; approved_by sahibinden farklı |

Bu invariantlar `Document.__post_init__` içinde kontrol edilir. Onay alanı dolu bir draft veya sahibi tarafından onaylanmış belge doğrudan kurulduğunda bile ValueError oluşur. Yapısal denetim onaylayanın güvenilir rolünü tek başına kanıtlamaz; rol üyeliği `workflow_step` içinde denetlenir.

`workflow_step` önce oturumun `USE` geçişini denetler. MFA tamamlanmamış, iptal edilmiş, süresi dolmuş veya başka aktöre ait oturum iş belgesini değiştiremez. Ardından eylemin sahiplik/rol koşulu, beklenen revizyon ve mevcut belge fazı kontrol edilir.

| Eylem | Kim yapar? | Durum koşulu | Etki |
|---|---|---|---|
| edit | Sahip | Her belge fazı | revision + 1; draft; bütün onay/gönderim alanları temiz |
| submit | Sahip | Yalnız draft | submitted; o revizyonun snapshot'ı |
| approve | Sahipten farklı kayıtlı onaylayan | Yalnız submitted | approved; onay revizyon ve aktöre bağlı |

Her yazma `expected_revision == document.revision` ister. Bu karşılaştırma burada ardışık olaylar için eski formu yakalar. Gerçek veri tabanında aynı atomik transaction içindeki conditional update olmadıkça yarış sorununu çözmez. Modelde kilit, CAS veya çok süreçli saklama yoktur.

`edit` aynı metni tekrar verse bile yeni revizyon oluşturur ve onayı kaldırır. Bu tasarım no-op edit'i ayırt etmeyi seçmemiştir; test bunu görünür kılar. Gerçek üründe farklı politika seçilebilir, fakat “metin eşitken onay sürer mi?” kararı örtük bırakılmamalıdır.

## Eski onayın işlem izi

Revizyon 1 önce gönderilir, sonra Boran tarafından onaylanır. Ayla metni değiştirince revizyon 2 draft olur; revizyon 1'in onayı yeni metne taşınmaz. Boran'ın bekleyen `expected_revision=1` kararı reddedilir. Ayla revizyon 2'yi yeniden gönderse bile eski karar hâlâ eski revizyonu işaret eder; yeniden değerlendirme ve `expected_revision=2` gerekir.

| Fixture adımı | Olay | Gözlenen sonuç | Belge |
|---|---|---|---|
| 1 | Ayla doğrudan MFA | wrong_order | draft, r1 |
| 3 | Birinci faktörden sonra submit | auth_wrong_order | draft, r1 |
| 5 | MFA sonrası submit | submitted | submitted, r1 |
| 8 | Boran approve r1 | approved | approved, r1 |
| 9 | Ayla edit r1 | draft | draft, r2; onay yok |
| 10 | Boran approve r1 | stale_revision | draft, r2 |
| 11 | Ayla submit r2 | submitted | submitted, r2 |
| 12 | Boran approve r1 | stale_revision | submitted, r2 |
| 13 | Boran approve r2 | approved | approved, r2 |
| 14 | Ayla, Boran oturumunda cancel | actor_mismatch | approved, r2 |
| 16 | İptal edilmiş Boran oturumu | auth_cancelled | approved, r2 |
| 17 | Ayla tam expiry anında edit | auth_expired | approved, r2 |

Oturumun süresi dolması bu örnekte geçmişte usulüne uygun verilmiş belge onayını kendiliğinden silmez; gelecekteki işlemi engeller. Onaylayanın rolü sonradan geri alınırsa mevcut onayın geçerliliği gibi ürün politikaları burada modellenmemiştir. Bu ayrım “oturum aktifliği” ile “iş belgesinin tarihsel durumu”nun neden ayrı tutulduğunu gösterir.

## Çalıştırma, girdi ve çıktı

Ek paket gerekmez. Komutlar çalışma dizininden bağımsızdır ve Fish'te doğrudan kullanılabilir:

> **Yayın dışında bırakılan kaynak bloğu:** Bu 2 satırlık yerel kaynak/çalıştırma/test bloğu kişisel çalışma dizinlerine bağlıydı. Yalnız yol metni değil, bloğun tamamı çıkarıldı. Ayrı proje ve test kaynakları bu sürümde dağıtılmıyor; bu bölüm tek başına çalıştırılabilir bir paket değildir.

Özel bir **yerel** fixture için `demo.py --input /tam/yol/senaryo.json` kullanılır. Sürücü en çok 32.768 bayt, 16 aktör ve 128 olay kabul eder. Yinelenen JSON alanları, NaN/Infinity, bilinmeyen alanlar, kayıt dışı aktörler, yanlış tipler ve tekil Unicode surrogate karakterler reddedilir. Belge metni boşluklardan ibaret olamaz ve en çok 2.000 karakterdir. JSON'a satır satır komut veya Python kodu gömmek desteklenmez; dosya yalnız veri olarak okunur.

Başarıda stdout'a JSON yazılır ve çıkış kodu 0'dır. `trace` olayların karar ve durumlarını, `document` son belgeyi, `sessions` oturum snapshot'larını gösterir. Girdi hatasında başarı JSON'u üretilmez; stderr'e `Fixture hatası:` açıklaması ve çıkış kodu 2 gelir. Argparse'ın kullanım hatası da 2 ile döner. Kasıtlı politika retleri fixture hatası değildir; normal trace içinde `allowed=false` olarak görünür.

Varsayılan 17 olayın sonunda belge `approved`, revizyon ve approved_revision 2, approved_by `boran`; Ayla `expired`, Boran `cancelled` durumundadır. `network_requests=0` alanı bu ağsız uygulamanın sabit kapsam beyanıdır; bir paket yakalama ölçümü değildir. Kaynaklarda ağ istemcisi veya dinleyici bulunmaması ayrıca incelendi.

Her çalıştırma sıfırdan bellek modeli kurar. Fixture dosyası değiştirilmez; durum kalıcı kaydedilmez. Tam girdi `fixtures/scenario.json`, bu çalıştırmadan üretilen tam çıktı `fixtures/expected.json` dosyalarındadır. Golden çıktı yanında bağımsız semantik beklentiler de sınanır; yalnız “kodun ürettiği yine kodun ürettiğine eşit” kontrolüyle yetinilmez.

## Testlerin anlamı ve doğrulama sınırı

2026-10-30, Python 3.14.8 üzerinde **21 unittest geçti**. Yedi authentication testi normal sıra, yanlış sıra/replay, tüm olaylarda aktör bağlama, tam expiry sınırı, terminal iptal, saat geri dönüşü ve tip kontrolünü işler. On bir workflow testi izinli onay, MFA ön koşulu, sahiplik, rol/görev ayrılığı, faz sırası, edit sonrası temizleme, eski revizyon, geçersiz metin, aynı metin politikası, terminal oturum ve illegal snapshot kombinasyonlarını kapsar. Üç fixture testi golden+semantik çıktı, boyut/şema sınırları ve stderr/exit kodu sözleşmesini kontrol eder.

Ret testleri yalnız `allowed=false` görmez; belge nesnesinin öncekiyle aynı kaldığını da denetler. Pozitif submit/approve ve revizyon 2'nin taze onayı, bütün işlemleri reddeden yanlış bir uygulamanın testlerden geçmesini önler. Geçmiş nesnenin değişmediği ayrıca kontrol edilir; bu geçmiş kopyanın yeniden kullanılamayacağı anlamına gelmez.

Bu sonuç gerçek MFA implementasyonu, gerçek kullanıcı kimliği, web oturum güvenliği, token replay koruması, brute-force sınırı, CSRF, log gizliliği, tenant ayrımı veya veritabanı transaction'ı doğrulamaz. Yetkili labda doğrulama yapılmadı; Academy hesabı ve öğrenme ilerlemesi bilinmiyor. Gerçek servis geliştirilirse durumun güvenilir saklanması, olayın kaynağı, eşzamanlı güncelleme, oturum rotasyonu ve audit politikası ayrıca tasarlanmalıdır.

## Alıştırmalar ve gerekçeli çözümler

1. MFA tamamlanmış Ayla, kendisini onaylayan kümesine ekleyen bir fixture ile kendi belgesini onaylayabilir mi? Kuralın hangi satır ilişkisi bunu belirler?
2. `expires_at=20` için 19 ve 20 anlarında iki kullanımın sonucunu tahmin et. Retten sonra hangi alanlar değişebilir?
3. Revizyon 1 onaylandıktan sonra metin değiştirilip revizyon 2 yeniden gönderiliyor. Eski onay butonunun r1 isteği neden yeni gönderime uygulanmamalıdır?
4. İptal sonucunu saklamayan bir çağıran, eski authenticated snapshot'ı yeniden kullanırsa model neden bunu küresel olarak engelleyemez? Bu düzeltmenin yeri neresidir?
5. `edit` için aynı metni gönderip onayın korunmasını istersek hangi sözleşme ve testler değişmelidir?

> **Success:** Çözümler
> 1. Hayır. Rol üyeliğine ek olarak `actor != document.owner` koşulu vardır. Bu örneğin görev ayrılığı politikası, “MFA tamamlandı” ve “onaylayan rolü var” koşullarından ayrıdır.
> 2. Saat geriye gitmiyorsa 19 izinli; 20 sınırı dışarıda olduğu için ret ve expired. last_seen 20'ye çıkar. İş akışı çağrısında belge aynı nesnedir. Yanlış aktör çağrısı ise bu modelde oturum saatini bile değiştirmez.
> 3. r1 kararı farklı içerik için verilmiştir. Gönderimin güncel olması, eski kararın güncel içeriği değerlendirdiğini kanıtlamaz. Beklenen revizyon r2 olmadan onay uygulanmaz; r2 için yeni karar pozitif kontrol olarak çalışır.
> 4. Fonksiyon yalnız verilen değeri görür; bellekteki bütün eski kopyaların otoritesini geri alamaz. Çağıran güncel sonucu saklamalıdır. Gerçek sistemde authoritative oturum deposu ve atomik revocation/expiry kontrolü gerekir; frozen dataclass bunu sağlamaz.
> 5. Önce ürün politikası yazılmalı: eşitlik hangi normalleştirilmiş içerikte ölçülecek, audit olayı oluşacak mı? Sonra aynı metin testinin revision/onay beklentisi değişir. Değişmiş metnin onayı temizleme testi ve stale approval testi aynen korunmalıdır.

## Tam kaynaklar

### state_models.py


```python
"""Ağsız öğretim modeli: doğrulanmış faktör olayları güvenilir test girdisidir.

Bu modül parola, MFA kodu, token veya cookie doğrulamaz. Actor/role/time/state
süreç içi güvenilir veridir; HTTP isteğinden doğrudan bu API'ye aktarılamaz.
"""
from dataclasses import dataclass, replace
from enum import Enum


def natural(value: int, name: str) -> None:
    if type(value) is not int or value < 0:
        raise ValueError(f"{name}: negatif olmayan int gerekli")


def unicode_scalar_text(value: str) -> bool:
    return isinstance(value, str) and all(not 0xD800 <= ord(c) <= 0xDFFF for c in value)


def identifier(value: str) -> None:
    if not unicode_scalar_text(value) or not value.strip() or len(value) > 80:
        raise ValueError("Aktör kimliği 1–80 karakter olmalı")


class AuthPhase(str, Enum):
    START = "start"
    FACTOR_ONE = "factor_one"
    AUTHENTICATED = "authenticated"
    CANCELLED = "cancelled"
    EXPIRED = "expired"


class AuthEvent(str, Enum):
    FIRST_FACTOR_VERIFIED = "first_factor_verified"
    MFA_VERIFIED = "mfa_verified"
    USE = "use"
    CANCEL = "cancel"


@dataclass(frozen=True)
class Session:
    actor: str
    phase: AuthPhase
    expires_at: int
    last_seen: int

    def __post_init__(self) -> None:
        identifier(self.actor)
        if not isinstance(self.phase, AuthPhase):
            raise ValueError("AuthPhase gerekli")
        natural(self.expires_at, "expires_at")
        natural(self.last_seen, "last_seen")
        if self.phase not in (AuthPhase.EXPIRED, AuthPhase.CANCELLED):
            if self.last_seen >= self.expires_at:
                raise ValueError("Etkin durum son kullanma anından önce olmalı")


def new_session(actor: str, now: int, ttl: int) -> Session:
    natural(now, "now")
    natural(ttl, "ttl")
    if ttl == 0:
        raise ValueError("ttl sıfır olamaz")
    return Session(actor, AuthPhase.START, now + ttl, now)


@dataclass(frozen=True)
class AuthResult:
    state: Session
    allowed: bool
    reason: str


def auth_step(state: Session, event: AuthEvent, actor: str, now: int) -> AuthResult:
    """Kimlik eşleşmesi→monoton saat→terminal/expiry→olay sırası.

    Ret de last_seen/expiry güncelleyebilir. Actor mismatch ve saat geri dönüşü
    özgün state'i döndürür. Sonuçtaki state'i bir sonraki çağrıda kullanın.
    """
    if not isinstance(event, AuthEvent):
        raise ValueError("AuthEvent gerekli")
    identifier(actor)
    natural(now, "now")
    if actor != state.actor:
        return AuthResult(state, False, "actor_mismatch")
    if now < state.last_seen:
        return AuthResult(state, False, "clock_rollback")
    if state.phase in (AuthPhase.CANCELLED, AuthPhase.EXPIRED):
        return AuthResult(replace(state, last_seen=now), False, state.phase.value)
    if now >= state.expires_at:
        return AuthResult(replace(state, phase=AuthPhase.EXPIRED, last_seen=now),
                          False, "expired")
    state = replace(state, last_seen=now)
    if event == AuthEvent.CANCEL:
        return AuthResult(replace(state, phase=AuthPhase.CANCELLED), True, "cancelled")
    if event == AuthEvent.FIRST_FACTOR_VERIFIED and state.phase == AuthPhase.START:
        return AuthResult(replace(state, phase=AuthPhase.FACTOR_ONE), True, "factor_one")
    if event == AuthEvent.MFA_VERIFIED and state.phase == AuthPhase.FACTOR_ONE:
        return AuthResult(replace(state, phase=AuthPhase.AUTHENTICATED), True,
                          "authenticated")
    if event == AuthEvent.USE and state.phase == AuthPhase.AUTHENTICATED:
        return AuthResult(state, True, "authenticated")
    return AuthResult(state, False, "wrong_order")


class DocumentPhase(str, Enum):
    DRAFT = "draft"
    SUBMITTED = "submitted"
    APPROVED = "approved"


class WorkflowEvent(str, Enum):
    EDIT = "edit"
    SUBMIT = "submit"
    APPROVE = "approve"


def valid_text(value: str) -> bool:
    return unicode_scalar_text(value) and 0 < len(value.strip()) and len(value) <= 2000


@dataclass(frozen=True)
class Document:
    owner: str
    text: str
    revision: int = 1
    phase: DocumentPhase = DocumentPhase.DRAFT
    submitted_revision: int | None = None
    approved_revision: int | None = None
    approved_by: str | None = None

    def __post_init__(self) -> None:
        identifier(self.owner)
        natural(self.revision, "revision")
        if self.revision == 0 or not valid_text(self.text):
            raise ValueError("Revizyon pozitif, metin 1–2000 karakter olmalı")
        if not isinstance(self.phase, DocumentPhase):
            raise ValueError("DocumentPhase gerekli")
        for value in (self.submitted_revision, self.approved_revision):
            if value is not None:
                natural(value, "snapshot revision")
        if self.phase == DocumentPhase.DRAFT:
            valid = all(v is None for v in (
                self.submitted_revision, self.approved_revision, self.approved_by))
        elif self.phase == DocumentPhase.SUBMITTED:
            valid = (self.submitted_revision == self.revision and
                     self.approved_revision is None and self.approved_by is None)
        else:
            if self.approved_by is not None:
                identifier(self.approved_by)
            valid = (self.submitted_revision == self.approved_revision == self.revision
                     and self.approved_by is not None and self.approved_by != self.owner)
        if not valid:
            raise ValueError("Belge durum invariantı ihlal edildi")


@dataclass(frozen=True)
class WorkflowResult:
    document: Document
    session: Session
    allowed: bool
    reason: str


def workflow_step(document: Document, event: WorkflowEvent, session: Session,
                  actor: str, now: int, expected_revision: int,
                  approvers: frozenset[str], new_text: str | None = None) -> WorkflowResult:
    """Tek süreçte bir olay. Transaction/kalıcı depolama garantisi vermez.

    approvers güvenilir uygulama yapılandırmasıdır. Belge ret durumunda aynı
    nesne olarak korunur; oturum zamanı ilerleyebilir veya süresi dolabilir.
    """
    if not isinstance(event, WorkflowEvent):
        raise ValueError("WorkflowEvent gerekli")
    natural(expected_revision, "expected_revision")
    if not isinstance(approvers, frozenset):
        raise ValueError("approvers için frozenset gerekli")
    for approver in approvers:
        identifier(approver)
    auth = auth_step(session, AuthEvent.USE, actor, now)

    def deny(reason: str) -> WorkflowResult:
        return WorkflowResult(document, auth.state, False, reason)

    if not auth.allowed:
        return deny("auth_" + auth.reason)
    if event in (WorkflowEvent.EDIT, WorkflowEvent.SUBMIT) and actor != document.owner:
        return deny("owner_required")
    if event == WorkflowEvent.APPROVE:
        if actor not in approvers or actor == document.owner:
            return deny("independent_approver_required")
    if expected_revision != document.revision:
        return deny("stale_revision")
    if event != WorkflowEvent.EDIT and new_text is not None:
        return deny("unexpected_text")
    if event == WorkflowEvent.EDIT:
        if not valid_text(new_text):
            return deny("invalid_text")
        updated = Document(document.owner, new_text, document.revision + 1)
    elif event == WorkflowEvent.SUBMIT:
        if document.phase != DocumentPhase.DRAFT:
            return deny("draft_required")
        updated = replace(document, phase=DocumentPhase.SUBMITTED,
                          submitted_revision=document.revision)
    else:
        if document.phase != DocumentPhase.SUBMITTED:
            return deny("submitted_required")
        updated = replace(document, phase=DocumentPhase.APPROVED,
                          approved_revision=document.revision, approved_by=actor)
    return WorkflowResult(updated, auth.state, True, updated.phase.value)
```

### demo.py


```python
"""JSON fixture okuyucusu; ağ/HTTP/credential katmanı içermez."""
import argparse
from dataclasses import asdict
import json
from pathlib import Path
import sys

from state_models import (AuthEvent, Document, WorkflowEvent, auth_step,
                          new_session, workflow_step)

MAX_BYTES = 32768


def exact_keys(value, keys):
    if not isinstance(value, dict) or set(value) != set(keys):
        raise ValueError("Fixture alanları sözleşmeyle eşleşmiyor")


def unique_object(pairs):
    result = {}
    for key, value in pairs:
        if key in result:
            raise ValueError("Yinelenen JSON alanı")
        result[key] = value
    return result


def load_fixture(path: Path):
    with path.open('rb') as stream:
        data = stream.read(MAX_BYTES + 1)
    if len(data) > MAX_BYTES:
        raise ValueError("Fixture 32768 bayttan büyük")
    return json.loads(data.decode('utf-8'), object_pairs_hook=unique_object,
                      parse_constant=lambda _: (_ for _ in ()).throw(
                          ValueError("Sonlu JSON değeri gerekli")))


def run_fixture(data):
    exact_keys(data, ('actors', 'approvers', 'document', 'events'))
    if not isinstance(data['actors'], list) or not 1 <= len(data['actors']) <= 16:
        raise ValueError("1–16 aktör gerekli")
    sessions = {}
    for row in data['actors']:
        exact_keys(row, ('id', 'ttl'))
        session = new_session(row['id'], 0, row['ttl'])
        if session.actor in sessions:
            raise ValueError("Yinelenen aktör")
        sessions[session.actor] = session
    if (not isinstance(data['approvers'], list) or
            not all(isinstance(a, str) and a in sessions for a in data['approvers'])):
        raise ValueError("Onaylayanlar kayıtlı aktör olmalı")
    if len(set(data['approvers'])) != len(data['approvers']):
        raise ValueError("Yinelenen onaylayan")
    approvers = frozenset(data['approvers'])
    exact_keys(data['document'], ('owner', 'text'))
    document = Document(**data['document'])
    if document.owner not in sessions:
        raise ValueError("Belge sahibi kayıtlı aktör olmalı")
    events = data['events']
    if not isinstance(events, list) or len(events) > 128:
        raise ValueError("En fazla 128 olay gerekli")
    trace = []
    for index, event in enumerate(events, 1):
        if not isinstance(event, dict):
            raise ValueError("Olay JSON nesnesi olmalı")
        kind = event.get('kind')
        keys = ['kind', 'session', 'actor', 'action', 'now']
        if kind == 'workflow':
            keys.append('expected_revision')
            if event.get('action') == 'edit':
                keys.append('new_text')
        elif kind != 'auth':
            raise ValueError("Olay türü auth veya workflow olmalı")
        exact_keys(event, keys)
        session_id = event['session']
        if not isinstance(session_id, str) or session_id not in sessions:
            raise ValueError("Bilinmeyen fixture oturumu")
        if not isinstance(event['actor'], str) or event['actor'] not in sessions:
            raise ValueError("Bilinmeyen fixture aktörü")
        if kind == 'auth':
            result = auth_step(sessions[session_id], AuthEvent(event['action']),
                               event['actor'], event['now'])
            sessions[session_id] = result.state
        else:
            result = workflow_step(document, WorkflowEvent(event['action']),
                                   sessions[session_id], event['actor'], event['now'],
                                   event['expected_revision'], approvers,
                                   event.get('new_text'))
            document, sessions[session_id] = result.document, result.session
        trace.append({'step': index, 'action': event['action'],
                      'allowed': result.allowed, 'reason': result.reason,
                      'auth_phase': sessions[session_id].phase.value,
                      'document_phase': document.phase.value,
                      'revision': document.revision,
                      'approved_revision': document.approved_revision})
    return {'trace': trace, 'document': asdict(document),
            'sessions': {key: asdict(value) for key, value in sorted(sessions.items())},
            'network_requests': 0}


def main(argv=None):
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument('--input', type=Path,
                        default=Path(__file__).parent / 'fixtures/scenario.json')
    args = parser.parse_args(argv)
    try:
        result = run_fixture(load_fixture(args.input))
    except (OSError, ValueError, TypeError, RecursionError) as error:
        print(f"Fixture hatası: {error}", file=sys.stderr)
        return 2
    print(json.dumps(result, ensure_ascii=False, indent=2))
    return 0


if __name__ == '__main__':
    raise SystemExit(main())
```

### test_state_models.py


```python
"""Tamamı yerel: model invariantları, negatif geçişler ve fixture sözleşmesi."""
from dataclasses import FrozenInstanceError, replace
from contextlib import redirect_stderr, redirect_stdout
import io
import json
from pathlib import Path
import tempfile
import unittest

from demo import load_fixture, main, run_fixture
from state_models import (AuthEvent as A, AuthPhase as P, Document,
                          DocumentPhase as D, Session, WorkflowEvent as W,
                          auth_step, new_session, workflow_step)


def authenticated(actor='ayla', ttl=100):
    first = auth_step(new_session(actor, 0, ttl), A.FIRST_FACTOR_VERIFIED, actor, 1)
    return auth_step(first.state, A.MFA_VERIFIED, actor, 2).state


class AuthenticationTests(unittest.TestCase):
    def test_ordered_flow_and_immutable_input(self):
        initial = new_session('ayla', 0, 20)
        one = auth_step(initial, A.FIRST_FACTOR_VERIFIED, 'ayla', 1)
        self.assertTrue(one.allowed)
        self.assertEqual(one.state.phase, P.FACTOR_ONE)
        two = auth_step(one.state, A.MFA_VERIFIED, 'ayla', 2)
        self.assertTrue(two.allowed)
        self.assertTrue(auth_step(two.state, A.USE, 'ayla', 3).allowed)
        self.assertEqual(initial.phase, P.START)
        with self.assertRaises(FrozenInstanceError):
            initial.phase = P.AUTHENTICATED

    def test_mfa_first_and_factor_replay_are_denied(self):
        initial = new_session('ayla', 0, 20)
        self.assertEqual(auth_step(initial, A.MFA_VERIFIED, 'ayla', 1).reason,
                         'wrong_order')
        state = authenticated()
        for event in (A.MFA_VERIFIED, A.FIRST_FACTOR_VERIFIED):
            result = auth_step(state, event, 'ayla', 3)
            self.assertFalse(result.allowed)
            self.assertEqual(result.state.phase, P.AUTHENTICATED)

    def test_actor_binding_for_every_event(self):
        for event in A:
            state = authenticated()
            result = auth_step(state, event, 'boran', 3)
            self.assertEqual(result.reason, 'actor_mismatch')
            self.assertIs(result.state, state)

    def test_expiry_boundary_and_no_deadline_extension(self):
        state = authenticated(ttl=10)
        self.assertEqual(state.expires_at, 10)
        self.assertTrue(auth_step(state, A.USE, 'ayla', 9).allowed)
        result = auth_step(state, A.USE, 'ayla', 10)
        self.assertFalse(result.allowed)
        self.assertEqual(result.state.phase, P.EXPIRED)
        self.assertEqual(result.state.last_seen, 10)
        for event in A:
            self.assertFalse(auth_step(result.state, event, 'ayla', 11).allowed)

    def test_cancel_is_terminal_and_not_a_reauthentication(self):
        for phase in (P.START, P.FACTOR_ONE, P.AUTHENTICATED):
            state = Session('ayla', phase, 100, 0)
            result = auth_step(state, A.CANCEL, 'ayla', 1)
            self.assertTrue(result.allowed)
            for event in A:
                again = auth_step(result.state, event, 'ayla', 2)
                self.assertFalse(again.allowed)
                self.assertEqual(again.state.phase, P.CANCELLED)

    def test_clock_rollback_retains_original(self):
        state = auth_step(authenticated(), A.USE, 'ayla', 8).state
        result = auth_step(state, A.CANCEL, 'ayla', 7)
        self.assertEqual(result.reason, 'clock_rollback')
        self.assertIs(result.state, state)

    def test_time_and_state_shapes_reject_boolean_or_negative(self):
        for bad in (True, -1, 1.5, '3'):
            with self.assertRaises(ValueError):
                new_session('ayla', bad, 10)
            with self.assertRaises(ValueError):
                auth_step(authenticated(), A.USE, 'ayla', bad)
        for bad in (0, True, -1):
            with self.assertRaises(ValueError):
                new_session('ayla', 0, bad)
        with self.assertRaises(ValueError):
            Session('ayla', P.START, 3, 3)


class WorkflowTests(unittest.TestCase):
    def setUp(self):
        self.document = Document('ayla', 'Etkinlik salonu planı')
        self.owner = authenticated('ayla')
        self.reviewer = authenticated('boran')
        self.approvers = frozenset({'boran'})

    def step(self, document, event, actor='ayla', session=None, revision=None,
             text=None, now=3, approvers=None):
        return workflow_step(document, event, session or (
            self.owner if actor == 'ayla' else self.reviewer), actor, now,
            document.revision if revision is None else revision,
            self.approvers if approvers is None else approvers, text)

    def submitted(self):
        return self.step(self.document, W.SUBMIT).document

    def approved(self):
        return self.step(self.submitted(), W.APPROVE, 'boran').document

    def test_positive_submit_approve_binds_current_revision(self):
        result = self.step(self.submitted(), W.APPROVE, 'boran')
        self.assertTrue(result.allowed)
        self.assertEqual(result.document.phase, D.APPROVED)
        self.assertEqual(result.document.approved_revision, 1)
        self.assertEqual(result.document.approved_by, 'boran')

    def test_pending_mfa_cannot_change_document(self):
        pending = auth_step(new_session('ayla', 0, 100),
                            A.FIRST_FACTOR_VERIFIED, 'ayla', 1).state
        result = self.step(self.document, W.SUBMIT, session=pending)
        self.assertFalse(result.allowed)
        self.assertIs(result.document, self.document)
        self.assertEqual(result.reason, 'auth_wrong_order')

    def test_owner_binding_for_edit_submit(self):
        for event in (W.EDIT, W.SUBMIT):
            result = self.step(self.document, event, 'boran', text='Yeni plan')
            self.assertEqual(result.reason, 'owner_required')
            self.assertIs(result.document, self.document)

    def test_role_and_separation_of_duties(self):
        doc = self.submitted()
        untrusted = self.step(doc, W.APPROVE, 'boran', approvers=frozenset())
        self.assertEqual(untrusted.reason, 'independent_approver_required')
        own = self.step(doc, W.APPROVE, 'ayla', approvers=frozenset({'ayla'}))
        self.assertEqual(own.reason, 'independent_approver_required')
        self.assertIs(own.document, doc)

    def test_approval_before_submission_and_replays_are_denied(self):
        result = self.step(self.document, W.APPROVE, 'boran')
        self.assertEqual(result.reason, 'submitted_required')
        doc = self.submitted()
        self.assertEqual(self.step(doc, W.SUBMIT).reason, 'draft_required')
        doc = self.approved()
        self.assertEqual(self.step(doc, W.APPROVE, 'boran').reason,
                         'submitted_required')

    def test_edit_invalidates_approval_and_preserves_previous_value(self):
        doc = self.approved()
        result = self.step(doc, W.EDIT, text='İkinci salon planı')
        self.assertTrue(result.allowed)
        updated = result.document
        self.assertEqual((updated.phase, updated.revision), (D.DRAFT, 2))
        self.assertIsNone(updated.submitted_revision)
        self.assertIsNone(updated.approved_revision)
        self.assertIsNone(updated.approved_by)
        self.assertEqual((doc.phase, doc.revision), (D.APPROVED, 1))

    def test_late_approval_rejected_after_edit_and_resubmit(self):
        doc = self.step(self.submitted(), W.EDIT, text='Güncel plan').document
        doc = self.step(doc, W.SUBMIT).document
        late = self.step(doc, W.APPROVE, 'boran', revision=1)
        self.assertEqual(late.reason, 'stale_revision')
        self.assertIs(late.document, doc)
        fresh = self.step(doc, W.APPROVE, 'boran', revision=2)
        self.assertTrue(fresh.allowed)
        self.assertEqual(fresh.document.approved_revision, 2)

    def test_stale_edit_and_invalid_text_leave_document_unchanged(self):
        doc = self.document
        result = self.step(doc, W.EDIT, revision=0, text='Yeni plan')
        self.assertEqual(result.reason, 'stale_revision')
        self.assertIs(result.document, doc)
        for text in ('', '   ', 'x' * 2001, '\ud800', 4, None):
            result = self.step(doc, W.EDIT, text=text)
            self.assertEqual(result.reason, 'invalid_text')
            self.assertIs(result.document, doc)
        self.assertEqual(self.step(doc, W.SUBMIT, text='fazla alan').reason,
                         'unexpected_text')

    def test_same_text_edit_is_still_a_new_revision(self):
        doc = self.approved()
        result = self.step(doc, W.EDIT, text=doc.text)
        self.assertEqual((result.document.revision, result.document.phase),
                         (2, D.DRAFT))

    def test_expired_cancelled_and_actor_mismatch_cannot_mutate_document(self):
        cases = [(self.owner, 100, 'auth_expired'),
                 (auth_step(self.owner, A.CANCEL, 'ayla', 3).state,
                  4, 'auth_cancelled'),
                 (self.reviewer, 3, 'auth_actor_mismatch')]
        for session, now, reason in cases:
            result = self.step(self.document, W.SUBMIT, session=session, now=now)
            self.assertEqual(result.reason, reason)
            self.assertIs(result.document, self.document)

    def test_illegal_snapshot_combinations_fail_at_construction(self):
        for changes in ({'approved_revision': 1},
                        {'phase': D.SUBMITTED},
                        {'phase': D.APPROVED, 'submitted_revision': 1,
                         'approved_revision': 1, 'approved_by': 'ayla'},
                        {'revision': True}, {'submitted_revision': True}):
            with self.assertRaises(ValueError):
                replace(self.document, **changes)


class FixtureTests(unittest.TestCase):
    def test_scenario_golden_and_independent_semantic_assertions(self):
        folder = Path(__file__).parent / 'fixtures'
        result = run_fixture(load_fixture(folder / 'scenario.json'))
        expected = json.loads((folder / 'expected.json').read_text())
        self.assertEqual(result, expected)
        self.assertEqual(result['document']['phase'], 'approved')
        self.assertEqual(result['document']['approved_revision'], 2)
        self.assertEqual(result['sessions']['ayla']['phase'], 'expired')
        self.assertEqual(result['sessions']['boran']['phase'], 'cancelled')
        self.assertEqual(result['network_requests'], 0)
        reasons = {row['reason'] for row in result['trace'] if not row['allowed']}
        self.assertTrue({'wrong_order', 'stale_revision', 'actor_mismatch',
                         'auth_cancelled', 'auth_expired'} <= reasons)

    def test_fixture_bounds_unknown_fields_and_actor_shape(self):
        data = load_fixture(Path(__file__).parent / 'fixtures/scenario.json')
        for field, value in [('events', [{}] * 129), ('actors', []),
                             ('approvers', ['unknown'])]:
            with self.assertRaises(ValueError):
                run_fixture({**data, field: value})
        with self.assertRaises(ValueError):
            run_fixture({**data, 'role': 'admin'})
        with self.assertRaises(ValueError):
            run_fixture({**data, 'actors': [data['actors'][0]] * 2})

    def test_cli_input_errors_are_stderr_exit_two(self):
        samples = [b'{"x":1,"x":2}', b'NaN', b'{}', b'x' * 32769,
                   b'\xff', b'[' * 1100 + b']' * 1100]
        with tempfile.TemporaryDirectory() as temporary:
            path = Path(temporary) / 'bad.json'
            for sample in samples:
                path.write_bytes(sample)
                out, err = io.StringIO(), io.StringIO()
                with redirect_stdout(out), redirect_stderr(err):
                    status = main(['--input', str(path)])
                self.assertEqual(status, 2)
                self.assertEqual(out.getvalue(), '')
                self.assertIn('Fixture hatası:', err.getvalue())


if __name__ == '__main__':
    unittest.main()
```

### fixtures/scenario.json


```json
{
  "actors": [
    {
      "id": "ayla",
      "ttl": 20
    },
    {
      "id": "boran",
      "ttl": 30
    }
  ],
  "approvers": [
    "boran"
  ],
  "document": {
    "owner": "ayla",
    "text": "Etkinlik salonu planı"
  },
  "events": [
    {
      "kind": "auth",
      "session": "ayla",
      "actor": "ayla",
      "action": "mfa_verified",
      "now": 1
    },
    {
      "kind": "auth",
      "session": "ayla",
      "actor": "ayla",
      "action": "first_factor_verified",
      "now": 2
    },
    {
      "kind": "workflow",
      "session": "ayla",
      "actor": "ayla",
      "action": "submit",
      "now": 3,
      "expected_revision": 1
    },
    {
      "kind": "auth",
      "session": "ayla",
      "actor": "ayla",
      "action": "mfa_verified",
      "now": 4
    },
    {
      "kind": "workflow",
      "session": "ayla",
      "actor": "ayla",
      "action": "submit",
      "now": 5,
      "expected_revision": 1
    },
    {
      "kind": "auth",
      "session": "boran",
      "actor": "boran",
      "action": "first_factor_verified",
      "now": 1
    },
    {
      "kind": "auth",
      "session": "boran",
      "actor": "boran",
      "action": "mfa_verified",
      "now": 2
    },
    {
      "kind": "workflow",
      "session": "boran",
      "actor": "boran",
      "action": "approve",
      "now": 6,
      "expected_revision": 1
    },
    {
      "kind": "workflow",
      "session": "ayla",
      "actor": "ayla",
      "action": "edit",
      "now": 7,
      "expected_revision": 1,
      "new_text": "İkinci salon planı"
    },
    {
      "kind": "workflow",
      "session": "boran",
      "actor": "boran",
      "action": "approve",
      "now": 8,
      "expected_revision": 1
    },
    {
      "kind": "workflow",
      "session": "ayla",
      "actor": "ayla",
      "action": "submit",
      "now": 9,
      "expected_revision": 2
    },
    {
      "kind": "workflow",
      "session": "boran",
      "actor": "boran",
      "action": "approve",
      "now": 10,
      "expected_revision": 1
    },
    {
      "kind": "workflow",
      "session": "boran",
      "actor": "boran",
      "action": "approve",
      "now": 11,
      "expected_revision": 2
    },
    {
      "kind": "auth",
      "session": "boran",
      "actor": "ayla",
      "action": "cancel",
      "now": 12
    },
    {
      "kind": "auth",
      "session": "boran",
      "actor": "boran",
      "action": "cancel",
      "now": 13
    },
    {
      "kind": "workflow",
      "session": "boran",
      "actor": "boran",
      "action": "approve",
      "now": 14,
      "expected_revision": 2
    },
    {
      "kind": "workflow",
      "session": "ayla",
      "actor": "ayla",
      "action": "edit",
      "now": 20,
      "expected_revision": 2,
      "new_text": "Süre dolduktan sonra değişiklik"
    }
  ]
}
```

### fixtures/expected.json


```json
{
  "trace": [
    {
      "step": 1,
      "action": "mfa_verified",
      "allowed": false,
      "reason": "wrong_order",
      "auth_phase": "start",
      "document_phase": "draft",
      "revision": 1,
      "approved_revision": null
    },
    {
      "step": 2,
      "action": "first_factor_verified",
      "allowed": true,
      "reason": "factor_one",
      "auth_phase": "factor_one",
      "document_phase": "draft",
      "revision": 1,
      "approved_revision": null
    },
    {
      "step": 3,
      "action": "submit",
      "allowed": false,
      "reason": "auth_wrong_order",
      "auth_phase": "factor_one",
      "document_phase": "draft",
      "revision": 1,
      "approved_revision": null
    },
    {
      "step": 4,
      "action": "mfa_verified",
      "allowed": true,
      "reason": "authenticated",
      "auth_phase": "authenticated",
      "document_phase": "draft",
      "revision": 1,
      "approved_revision": null
    },
    {
      "step": 5,
      "action": "submit",
      "allowed": true,
      "reason": "submitted",
      "auth_phase": "authenticated",
      "document_phase": "submitted",
      "revision": 1,
      "approved_revision": null
    },
    {
      "step": 6,
      "action": "first_factor_verified",
      "allowed": true,
      "reason": "factor_one",
      "auth_phase": "factor_one",
      "document_phase": "submitted",
      "revision": 1,
      "approved_revision": null
    },
    {
      "step": 7,
      "action": "mfa_verified",
      "allowed": true,
      "reason": "authenticated",
      "auth_phase": "authenticated",
      "document_phase": "submitted",
      "revision": 1,
      "approved_revision": null
    },
    {
      "step": 8,
      "action": "approve",
      "allowed": true,
      "reason": "approved",
      "auth_phase": "authenticated",
      "document_phase": "approved",
      "revision": 1,
      "approved_revision": 1
    },
    {
      "step": 9,
      "action": "edit",
      "allowed": true,
      "reason": "draft",
      "auth_phase": "authenticated",
      "document_phase": "draft",
      "revision": 2,
      "approved_revision": null
    },
    {
      "step": 10,
      "action": "approve",
      "allowed": false,
      "reason": "stale_revision",
      "auth_phase": "authenticated",
      "document_phase": "draft",
      "revision": 2,
      "approved_revision": null
    },
    {
      "step": 11,
      "action": "submit",
      "allowed": true,
      "reason": "submitted",
      "auth_phase": "authenticated",
      "document_phase": "submitted",
      "revision": 2,
      "approved_revision": null
    },
    {
      "step": 12,
      "action": "approve",
      "allowed": false,
      "reason": "stale_revision",
      "auth_phase": "authenticated",
      "document_phase": "submitted",
      "revision": 2,
      "approved_revision": null
    },
    {
      "step": 13,
      "action": "approve",
      "allowed": true,
      "reason": "approved",
      "auth_phase": "authenticated",
      "document_phase": "approved",
      "revision": 2,
      "approved_revision": 2
    },
    {
      "step": 14,
      "action": "cancel",
      "allowed": false,
      "reason": "actor_mismatch",
      "auth_phase": "authenticated",
      "document_phase": "approved",
      "revision": 2,
      "approved_revision": 2
    },
    {
      "step": 15,
      "action": "cancel",
      "allowed": true,
      "reason": "cancelled",
      "auth_phase": "cancelled",
      "document_phase": "approved",
      "revision": 2,
      "approved_revision": 2
    },
    {
      "step": 16,
      "action": "approve",
      "allowed": false,
      "reason": "auth_cancelled",
      "auth_phase": "cancelled",
      "document_phase": "approved",
      "revision": 2,
      "approved_revision": 2
    },
    {
      "step": 17,
      "action": "edit",
      "allowed": false,
      "reason": "auth_expired",
      "auth_phase": "expired",
      "document_phase": "approved",
      "revision": 2,
      "approved_revision": 2
    }
  ],
  "document": {
    "owner": "ayla",
    "text": "İkinci salon planı",
    "revision": 2,
    "phase": "approved",
    "submitted_revision": 2,
    "approved_revision": 2,
    "approved_by": "boran"
  },
  "sessions": {
    "ayla": {
      "actor": "ayla",
      "phase": "expired",
      "expires_at": 20,
      "last_seen": 20
    },
    "boran": {
      "actor": "boran",
      "phase": "cancelled",
      "expires_at": 30,
      "last_seen": 14
    }
  },
  "network_requests": 0
}
```

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/authentication)
- [portswigger.net](https://portswigger.net/web-security/logic-flaws)
