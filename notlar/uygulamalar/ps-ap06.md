---
id: ps-ap06
title: Yarış Durumu Atomik Kapasite ve Idempotency Uygulaması
tur: uygulama
seviye: orta
on_kosullar:
- PF11
- PF10
kaynaklar:
- https://portswigger.net/web-security/race-conditions
- https://docs.python.org/3.14/library/threading.html
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF11](../temeller/ps-pf11.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı  

# Yarış Durumu Atomik Kapasite ve Idempotency Uygulaması

## Uygulamanın amacı ve sınırı

Bir atölyede bir koltuk kalmıştır. İki başvurunun aynı eski kapasiteyi okuyup ikisinin de kabul edilmesini sabit bir yürütme sırasıyla göster. Sonra kontrol, kayıt ve sayaç değişimini aynı kritik bölüme alan modeli çalıştır. Son olarak tekrar gönderilen aynı mantıksal isteğin iki iş etkisi üretmemesini denetle.

Bu proje kullanıcı için sıfırdan yazılmıştır; PortSwigger labı, gerçek satış sistemi veya ağ yük aracı değildir. Yalnız bellek, generator ve en fazla sekiz yerel iş parçacığı kullanılır. HTTP istemcisi, socket, harici hedef, credential, veritabanı ve dosya yazma yoktur. Proje komutları JSON veya test raporunu terminale yazar. Python 3.14.8 ile doğrulandı; üçüncü taraf paket gerekmez.

Ön koşullar PF11 ve PF10; Python arka planı Python Ana Harita (bu derleme dışında). [Academy race dersi](https://portswigger.net/web-security/race-conditions), atomiklik ve iş invariant'ı için öğrenme bağlamıdır. Örnek tasarımı ve test matrisi özgündür. Python [Lock API](https://docs.python.org/3.14/library/threading.html#lock-objects) ve thread koordinasyonu tamamlayıcı resmî kaynaklardır.

## Normal davranış ve invariant

Kapasite bir ise ilk tekil başvuru kabul edilir, ikincisi reddedilir. Korunan koşullar:

- Kabul edilen koltukların toplamı başlangıç kapasitesini aşmaz.
- Kalan koltuk ile kabul edilen koltuk toplamı başlangıç kapasitesine eşittir.
- Aynı aktör/anahtar ve aynı içerik tekrarında yeni iş etkisi oluşmaz.
- Aynı aktör/anahtar farklı içerikle tekrarında sessizce yeni işlem yapılmaz.

`accepted_requests`, kaç benzersiz mantıksal başvurunun kabul edildiğini; `accepted_units` toplam koltuğu sayar. HTTP yanıt sayısını bunlardan biri yerine kullanmıyoruz. Örneğin iki koltuk isteyen bir başvuru bir request, iki unit üretir.

## Hatalı modeli rastlantısız üret

`naive_schedule` iki generator çalıştırır. A ve B'nin ilk adımı kapasiteyi okur, ikinci adımı o eski okuma üzerinden kabul/yazma kararını verir. `AABB` sırayla çalışan baseline'dır. `ABAB` ise iki okumayı iki yazmadan önce yapar. `all_schedules` ikişer adımın altı benzersiz sırasını üretir.

Gerçek çalışmada `AABB` ve `BBAA` invariant'ı korudu. `ABAB`, `ABBA`, `BAAB`, `BABA` kapasiteyi aştı. Her hatalı sırada son remaining=0 olduğu halde iki başvuru kabul edildi. Dolayısıyla yalnız negatif sayaç arayan bir kontrol hatayı bulamıyor.

Bu sonuç “gerçek ağda altı durumun dördü gerçekleşir” veya “başarı olasılığı yüzde 67” demek değildir. Sıralar eşit olasılıklı varsayılmadı; yalnız iki adımlı modelin mümkün yürütmeleri tarandı. Model, gerçek veritabanının isolation seviyesini ya da web sunucusunun zamanlamasını simüle etmez.

## Atomik düzeltmenin sınırı

`AtomicWorkshop.reserve` tek paylaşılan `Lock` altında eski idempotency kaydını bulur, yeni isteğin kapasitesini kontrol eder, sonucu kaydeder ve sayacı değiştirir. `snapshot` aynı kilidi kullanır; okuyucu kritik bölümün ortasındaki durumu görmez. Her isteğe ayrı kilit üretmek bu sözleşmeyi sağlamaz.

Bu bir bellek içi tek süreç modelidir. Kullanıcı kimlik doğrulaması yoktur: `actor` testin verdiği sentetik isimdir. Kalıcı veri, process crash sonrası geri kazanım, iki uygulama sunucusunun koordinasyonu ve dış servis çağrıları çözülmüş değildir. Kilit, rollback veya durability sağlamaz. Bu yüzden modeli üretim rezervasyon uygulaması olarak sunmuyoruz.

## Tekrar ve çatışma davranışı

`("A", "request-1", 1)` ilk kez kabul edilirse aynı çağrı aynı immutable sonuç nesnesini döndürür. Kapasite yeniden azalmaz. Aynı A/anahtar ile amount=2 istenirse `Conflict` oluşur; eski sonuç korunur. B'nin aynı anahtar metnini kullanması farklı bir mantıksal istektir, çünkü anahtar aktöre bağlıdır.

Reddedilen sonuç da kaydedilir. Modelde kapasite artırma yoktur; sonradan stok ekleme tasarlansaydı ret sonuçlarının tekrar politikası ayrıca kararlaştırılmalıydı. Anahtarların süresi ve temizliği de bu küçük uygulamanın kapsamı dışındadır. Bu sınırlardan dolayı “idempotency ekledik, tüm yarışlar bitti” çıkarımı yapılmaz.

## Çalıştırma

Her çalışma dizininden, fish uyumlu komutlar:

> **Yayın dışında bırakılan kaynak bloğu:** Bu 2 satırlık yerel kaynak/çalıştırma/test bloğu kişisel çalışma dizinlerine bağlıydı. Yalnız yol metni değil, bloğun tamamı çıkarıldı. Ayrı proje ve test kaynakları bu sürümde dağıtılmıyor; bu bölüm tek başına çalıştırılabilir bir paket değildir.

İlk komut altı hatalı model sırasını, üç güvenli çağrının sonuçlarını ve snapshot'ı gösterir. Güvenli örnekte A ilk çağrıda ve tekrar yanıtında accepted=true görür, B accepted=false alır. Son durum capacity=1, remaining=0, accepted_requests=1, accepted_units=1, recorded_requests=2 olur. Bu değerler 2026-10-30 yerel çalışmasında gözlendi; elle uydurulan lab çıktısı değildir.

## Doğrulama matrisi

**14 test geçti.** Testler yalnız “program kapanmadı” ölçmez: beklenen invariant, ret, tekrar ve son durum için assert kullanır.

| Deneme | Gözlenen sözleşme |
|---|---|
| Altı sabit sıra | İki baseline geçer, dört iç içe sıra kapasiteyi aşar |
| Sıfır kapasite | Başvuru reddedilir, kabul sayısı sıfırdır |
| Geçersiz miktar/kimlik | Hata oluşur, durum değişmez |
| Aynı anahtar/aynı içerik | Aynı sonuç, bir etki |
| Aynı anahtar/farklı içerik | Conflict, durum değişmez |
| Farklı aktör/aynı metinsel anahtar | Ayrı mantıksal istekler |
| Sekiz farklı yerel çağrı | Bir kabul, bir koltuk etkisi |
| Sekiz aynı yerel çağrı | Sekiz başarılı cevap, bir koltuk etkisi |

Son iki deneyde Barrier, sekiz worker'ın başlangıç noktasını koordine eder; üç saniyelik bariyer ve beş saniyelik future sınırları vardır. Başlangıç koordinasyonu, CPU'da aynı nanosaniyede çalışma iddiası değildir. Hangi worker'ın kazanacağına test bağlanmaz; son invariant'a bağlanır.

Negatif kontrol olarak hatalı modelin gerçekten bozulması gerekir. Hatalı model de düzeltildiğinde testin “dört ihlal” beklentisi başarısız olur; böylece öğretici karşı örnek sessizce kaybolmaz. Güvenli modele kilitsiz kod eklenmesi gibi bir değişiklikte tek stress koşusunun geçmesi yeterli güvence olmaz; kritik bölüm sınırının incelemesi de gerekir.

## Teşhis ve aktarım

Testler çok yavaş bir makinede Barrier timeout verirse bunu kapasite açığı diye etiketleme. Hata worker başlangıcından kaynaklanabilir; traceback ve hangi assert'in çalıştığı ayrılır. Thread testlerinin tekrarlanması belirli bir zaman penceresini ispatlamaz. Deterministik generator modeli ile gerçek Lock testinin kanıt düzeyi farklıdır.

Kök düzeltme kontrol ve kullanım arasındaki ortak durumu korur. Aynı fikir veritabanına taşınacaksa transaction sınırı, uygun isolation, koşullu güncelleme ve constraint'ler o motor üzerinde yeniden test edilmelidir. Burada veritabanına ait sonuç üretilmedi.

## Alıştırmalar

1. Kapasiteyi üç yap; A iki koltuk, B iki koltuk, C bir koltuk istediğinde beklenen sonucu hesapla.
2. Sekiz accepted yanıtı neden sekiz koltuğu ispatlamaz?
3. Aynı anahtarın farklı miktarla tekrarını kabul etmek neyi belirsizleştirir?
4. İki AtomicWorkshop nesnesinin aynı etkinliği temsil ettiğini varsay. İkisine de capacity=1 vermek ortak sınırı korur mu?

> **Success:** Açıklamalı çözümler
> 1. Sırayla A kabul, B ret, C kabul; toplam üç koltuk. B reddinin kaydı ikinci bir koltuk tüketmez.
> 2. Aynı mantıksal işlemin kayıtlı sonucuna sekiz defa cevap verilmiş olabilir; iş etkisi ayrı ölçülür.
> 3. Önceki işlem ile yeni istek içeriği aynı kimliği paylaşır. Sessiz yeniden yorumlama yerine model açık çatışma döndürür.
> 4. Hayır. Ayrı kilit ve sayaçlar iki ayrı otorite üretir. Paylaşılan verinin sınırı ortak bir mekanizmayla kurulmalıdır.

## Tam kaynaklar


```python
"""One workshop capacity, pure local schedules, and an in-memory atomic model.

No HTTP, sockets, credentials, files, or external service calls. Not a production
reservation system: no durability, multiprocess coordination or authentication.
"""
from dataclasses import dataclass
from itertools import permutations
from threading import Lock
import json

@dataclass(frozen=True)
class Reservation:
    actor: str
    key: str
    amount: int
    accepted: bool
    reason: str

class Conflict(ValueError):
    """The same actor/key was reused for a different request."""

def positive_int(value, *, allow_zero=False):
    if type(value) is not int or value < (0 if allow_zero else 1):
        raise ValueError("Beklenen değer uygun sınırda bir tamsayı olmalı")
    return value

def identifier(value):
    if not isinstance(value,str) or not value.strip() or len(value)>64:
        raise ValueError("Kimlik 1–64 karakterlik dolu bir string olmalı")
    return value

class AtomicWorkshop:
    def __init__(self,capacity):
        self._capacity=positive_int(capacity,allow_zero=True)
        self._remaining=capacity
        self._records={}
        self._lock=Lock()

    def reserve(self,actor,key,amount=1):
        """Atomically check capacity and record one logical operation.

        actor is a caller-supplied synthetic identity, not authenticated input.
        Repeated denied requests return the same denial; there is no restocking.
        """
        identifier(actor);identifier(key);positive_int(amount)
        with self._lock:
            previous=self._records.get((actor,key))
            if previous is not None:
                if previous.amount!=amount:
                    raise Conflict("Aynı aktör/anahtar farklı içerikle tekrarlandı")
                return previous
            accepted=amount<=self._remaining
            result=Reservation(actor,key,amount,accepted,"accepted" if accepted else "full")
            self._records[(actor,key)]=result
            if accepted:self._remaining-=amount
            return result

    def snapshot(self):
        with self._lock:
            accepted=[r for r in self._records.values() if r.accepted]
            return {
                "capacity":self._capacity,
                "remaining":self._remaining,
                "accepted_requests":len(accepted),
                "accepted_units":sum(r.amount for r in accepted),
                "recorded_requests":len(self._records),
            }

def naive_schedule(order):
    """Run the two read/write steps of A and B in an explicit fixed order."""
    if len(order)!=4 or sorted(order)!=["A","A","B","B"]:
        raise ValueError("Plan A ve B için ikişer adım içermeli")
    state={"remaining":1,"accepted":[]}
    def request(actor):
        observed=state["remaining"]
        yield {"actor":actor,"step":"read","observed":observed}
        if observed>0:
            state["remaining"]=observed-1
            state["accepted"].append(actor)
            yield {"actor":actor,"step":"write","accepted":True}
        else:
            yield {"actor":actor,"step":"reject","accepted":False}
    jobs={actor:request(actor) for actor in ("A","B")}
    trace=[next(jobs[actor]) for actor in order]
    return {
        "schedule":"".join(order),"trace":trace,"remaining":state["remaining"],
        "accepted":state["accepted"],
        "invariant":len(state["accepted"])<=1 and state["remaining"]+len(state["accepted"])==1,
    }

def all_schedules():
    return [naive_schedule(order) for order in sorted(set(permutations("AABB")))]

def demo():
    shop=AtomicWorkshop(1)
    a=shop.reserve("A","request-1")
    repeat=shop.reserve("A","request-1")
    b=shop.reserve("B","request-2")
    return {
        "unsafe_schedules":all_schedules(),
        "safe_results":[a.__dict__,repeat.__dict__,b.__dict__],
        "safe_snapshot":shop.snapshot(),
        "scope":"yalnız yerel bellek; ağ erişimi yok",
    }

if __name__=="__main__":
    print(json.dumps(demo(),ensure_ascii=False,indent=2))
```

### Davranış testleri


```python
"""Behavior checks with fixed data and bounded local thread coordination."""
from concurrent.futures import ThreadPoolExecutor
from threading import Barrier
import unittest
from reservations import AtomicWorkshop,Conflict,all_schedules,naive_schedule

class ReservationTests(unittest.TestCase):
    def test_every_two_request_schedule_is_enumerated(self):
        results=all_schedules()
        self.assertEqual(len(results),6)
        self.assertEqual({x["schedule"] for x in results if x["invariant"]},{"AABB","BBAA"})
        self.assertEqual(sum(not x["invariant"] for x in results),4)

    def test_counter_alone_hides_overbooking(self):
        result=naive_schedule("ABAB")
        self.assertEqual(result["remaining"],0)
        self.assertEqual(result["accepted"],["A","B"])
        self.assertFalse(result["invariant"])

    def test_invalid_schedule_is_rejected(self):
        for value in ("AAB","AAAA","ABAC"):
            with self.subTest(value=value),self.assertRaises(ValueError):naive_schedule(value)

    def test_serial_atomic_requests_preserve_capacity(self):
        shop=AtomicWorkshop(1)
        self.assertTrue(shop.reserve("A","a").accepted)
        self.assertFalse(shop.reserve("B","b").accepted)
        self.assertEqual(shop.snapshot(),{"capacity":1,"remaining":0,"accepted_requests":1,"accepted_units":1,"recorded_requests":2})

    def test_zero_capacity_rejects(self):
        shop=AtomicWorkshop(0)
        self.assertFalse(shop.reserve("A","a").accepted)
        self.assertEqual(shop.snapshot()["accepted_units"],0)

    def test_invalid_capacity_and_amount(self):
        for value in (-1,True,1.5,"1"):
            with self.subTest(value=value),self.assertRaises(ValueError):AtomicWorkshop(value)
        shop=AtomicWorkshop(3)
        for amount in (0,-1,True,1.5):
            with self.subTest(amount=amount),self.assertRaises(ValueError):shop.reserve("A","a",amount)
        self.assertEqual(shop.snapshot()["remaining"],3)
        self.assertEqual(shop.snapshot()["recorded_requests"],0)

    def test_invalid_identifiers_do_not_mutate(self):
        shop=AtomicWorkshop(1)
        for bad in (""," ",None,"a"*65):
            with self.subTest(bad=bad),self.assertRaises(ValueError):shop.reserve(bad,"a")
            with self.subTest(bad=bad),self.assertRaises(ValueError):shop.reserve("A",bad)
        self.assertEqual(shop.snapshot()["recorded_requests"],0)

    def test_replay_returns_same_result_without_new_effect(self):
        shop=AtomicWorkshop(3)
        a=shop.reserve("A","a",2)
        self.assertIs(shop.reserve("A","a",2),a)
        self.assertEqual(shop.snapshot()["accepted_units"],2)
        self.assertEqual(shop.snapshot()["remaining"],1)

    def test_key_content_conflict_preserves_state(self):
        shop=AtomicWorkshop(3);shop.reserve("A","a",1)
        before=shop.snapshot()
        with self.assertRaises(Conflict):shop.reserve("A","a",2)
        self.assertEqual(shop.snapshot(),before)

    def test_keys_are_bound_to_actor(self):
        shop=AtomicWorkshop(2)
        self.assertTrue(shop.reserve("A","same").accepted)
        self.assertTrue(shop.reserve("B","same").accepted)
        self.assertEqual(shop.snapshot()["accepted_requests"],2)

    def test_denied_replay_is_stable(self):
        shop=AtomicWorkshop(1);first=shop.reserve("A","a",2)
        self.assertFalse(first.accepted)
        self.assertIs(shop.reserve("A","a",2),first)
        self.assertEqual(shop.snapshot()["remaining"],1)

    def test_amount_and_snapshot_are_independent(self):
        shop=AtomicWorkshop(3)
        self.assertTrue(shop.reserve("A","a",2).accepted)
        self.assertFalse(shop.reserve("B","b",2).accepted)
        self.assertTrue(shop.reserve("C","c",1).accepted)
        view=shop.snapshot();view["remaining"]=100
        self.assertEqual(shop.snapshot()["remaining"],0)
        self.assertEqual(shop.snapshot()["accepted_units"],3)

    def run_concurrent(self,same_key):
        shop=AtomicWorkshop(1);gate=Barrier(8,timeout=3)
        def action(i):
            gate.wait()
            return shop.reserve("A" if same_key else str(i),"same" if same_key else str(i))
        with ThreadPoolExecutor(max_workers=8) as pool:
            futures=[pool.submit(action,i) for i in range(8)]
            results=[f.result(timeout=5) for f in futures]
        return shop,results

    def test_concurrent_distinct_requests_have_one_effect(self):
        shop,results=self.run_concurrent(False)
        self.assertEqual(sum(r.accepted for r in results),1)
        self.assertEqual(shop.snapshot()["accepted_units"],1)
        self.assertEqual(shop.snapshot()["recorded_requests"],8)

    def test_concurrent_replays_have_eight_replies_but_one_effect(self):
        shop,results=self.run_concurrent(True)
        self.assertEqual(sum(r.accepted for r in results),8)
        self.assertTrue(all(r is results[0] for r in results))
        self.assertEqual(shop.snapshot()["accepted_requests"],1)
        self.assertEqual(shop.snapshot()["accepted_units"],1)
        self.assertEqual(shop.snapshot()["recorded_requests"],1)

if __name__=="__main__":unittest.main(verbosity=2)
```

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/race-conditions)
- [docs.python.org](https://docs.python.org/3.14/library/threading.html)
