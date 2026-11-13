---
id: ps-ap02
title: Yetki Matrisi ve Süreç İçi Yerel API Testleri
tur: uygulama
seviye: orta
on_kosullar:
- PF03
- PF10
kaynaklar:
- https://portswigger.net/web-security/access-control
- https://docs.python.org/3.14/library/wsgiref.html
- https://peps.python.org/pep-3333/
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF03](../temeller/ps-pf03.md), [PF10](../temeller/ps-pf10.md)

**Seviye:** orta  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı  

# Yetki Matrisi ve Süreç İçi Yerel API Testleri

## Problem ve öğrenme hedefi

PF03'teki kullanıcı–rol–tenant–nesne tablosunu çalışan API sözleşmesine dönüştür. İzinli okuma/yazmanın yanında yatay, dikey, tenant, alan ve nesne durumu sınırlarını gözle. Başarı kriteri her isteğin reddedilmesi değil; yalnız politika tarafından izin verilen iş etkisinin oluşmasıdır.

Bu uygulama kasa için özgün yazıldı. Sentetik kullanıcılar ve dört küçük rapor bellekte tutulur. Gerçek API hesabı, kişisel veri veya credential kullanılmaz. `FAKE_ECE` gibi herkesçe görülebilen fixture isimleri gerçek authentication mekanizması değildir. Port açılmaz; WSGI callable süreç içinde çağrılır. Python 3.14.8 standart kütüphanesi yeterlidir.

İlgili genel not: Yetkilendirme ve İş Mantığı Güvenliği (bu derleme dışında). [Academy access control](https://portswigger.net/web-security/access-control#how-to-prevent-access-control-vulnerabilities), merkezi politika, varsayılan ret ve kontrollerin sınanması için kaynak bağlamıdır. Örnekteki iş politikası bu atölyeye aittir.

## Normal iş politikası

Ece ve Can, Mavi tenant'ında member; Mert aynı tenant'ta manager; Ada, Yeşil tenant'ında manager'dır. Ece'nin bir taslağı ve bir yayımlanmış raporu; Can ve Ada'nın birer taslağı vardır.

Okuma izni aynı tenant içinde sahip veya manager olmayı gerektirir. Düzenleme daha dardır: aynı tenant, sahiplik ve draft durumu birlikte aranır. Manager rolü başkasının raporunu düzenleme izni vermez. Yönetim özeti yalnız manager içindir ve yalnız kendi tenant'ının sayısını döndürür. Bunlar evrensel ürün kuralları değildir; testin önceden tanımlanmış beklentileridir.

| Aktör | Nesne | GET | PATCH title | Gerekçe |
|---|---|---:|---:|---|
| Anonim | Ece taslağı | 401 | 401 | Kimlik bağlamı yok |
| Ece | Ece taslağı | 200 | 200 | Sahip ve draft |
| Ece | Can taslağı | 403 | 403 | Başka sahibin nesnesi |
| Mert | Ece taslağı | 200 | 403 | Manager okur; sahip değildir |
| Ada | Ece taslağı | 403 | 403 | Tenant farklı |
| Ece | Ece yayını | 200 | 409 | Okunur, düzenlenemez |
| Ada | Ada taslağı | 200 | 200 | Kendi tenant ve taslağı |

`/admin/summary` için Ece 403, Mert Mavi'ye ait 3, Ada Yeşil'e ait 1 rapor sayısı alır. Yönetici rolünü tüm tenant'lara yaymak bu sözleşmeyi ihlal eder.

## Veri akışı ve API sınırı

~~~mermaid
flowchart LR
    H["Yerel WSGI harness"] --> V["WSGI arayüz denetimi"]
    V --> A["Sentetik aktör eşlemesi"]
    A --> R["Route ve girdi şeması"]
    R --> P["Tenant sahiplik rol durum"]
    P --> M["Kilit altında durum değişimi"]
    M --> J["Sınırlı JSON yanıtı"]
~~~

`GET /reports/{id}` okur; `PATCH /reports/{id}` yalnız title alanını değiştirir. Yanıt id, title ve state içerir. İstemci owner, tenant, role veya state göndererek bunları değiştiremez. Bilinmeyen alan sessizce yok sayılmak yerine 400 ile reddedilir. Bu seçim test edilebilir bir sözleşme sağlar.

Path, WSGI'nin `PATH_INFO` değeridir; bu deney raw URL decoding veya web sunucusu routing uyuşmazlıklarını doğrulamaz. Query desteği yoktur. `/Reports/...` ve sonuna slash eklenen alternatif yol mevcut route ile eşleşmez. Bu exact eşleme bütün web framework'lerinin davranışı olarak genellenmez.

## WSGI neden seçildi

[PEP 3333](https://peps.python.org/pep-3333/#the-application-framework-side), Python web uygulaması ile sunucu arasındaki callable sözleşmesini tanımlar: uygulama environment ve start_response alır, byte parçaları üretir. Harness bu sınırı kullanarak JSON kodlama, header ve body uzunluğunu gerçekten sınar. [wsgiref.validate](https://docs.python.org/3.14/library/wsgiref.html#module-wsgiref.validate) arayüz hatalarını yakalamaya yardımcı olur; belgenin de belirttiği gibi bütün uyumluluğu veya güvenliği kanıtlamaz.

Bu seçim yalnız servis fonksiyonunun dönüşünü kontrol etmekten daha geniştir, fakat gerçek TCP/HTTP server, TLS, proxy, browser cookie veya CORS deneyi değildir. Kullanıcıya yerel API testleri sağlanır; ağ üzerinde API dağıtımı yapılmış gibi sunulmaz.

## Girdi ve hata sözleşmesi

PATCH body en çok 4.096 bayt, Content-Type tam `application/json` ve title 1–80 karakter olmalıdır. Title yalnız boşluktan oluşamaz; kontrol karakterleri ve tekil UTF-16 surrogate değerleri reddedilir. Yinelenen JSON anahtarı belirsizliği kaldırmak için hata sayılır; standart dışı NaN/Infinity sabitleri kabul edilmez. Content-Length karakter sayısıyla değil bytes üzerinden hazırlanır.

| Durum | Sonuç |
|---|---|
| Tanınmayan sentetik oturum | 401 + WWW-Authenticate |
| Yetki ihlali | 403, veri değişmez |
| Bulunmayan nesne/yol | 404 |
| Desteklenmeyen yöntem | 405 + Allow |
| Yayımlanmış kendi nesnesini değiştirme | 409 |
| Aşırı büyük body | 413 |
| Desteklenmeyen içerik türü | 415 |
| Bozuk JSON/şema/eksik body | 400 |

Bu hata ayrımı ürün politikasıdır; kaynak varlığını gizlemek isteyen gerçek sistem farklı 403/404 sözleşmesi seçebilir. Burada yalnız sentetik veriler vardır. Başlıkların tutarlı olması herhangi bir gerçek uygulama güvenlik değerlendirmesinin yerine geçmez.

## Çalıştırma ve gözlenen çıktı

Fish uyumlu, çalışma dizininden bağımsız komutlar:

> **Yayın dışında bırakılan kaynak bloğu:** Bu 2 satırlık yerel kaynak/çalıştırma/test bloğu kişisel çalışma dizinlerine bağlıydı. Yalnız yol metni değil, bloğun tamamı çıkarıldı. Ayrı proje ve test kaynakları bu sürümde dağıtılmıyor; bu bölüm tek başına çalıştırılabilir bir paket değildir.

2026-10-30 çalışmasında demo Ece'nin kendi taslağını `LOCAL-MARKER` yaparken status=200 ve state_changed=true gösterdi. Ece→Can, Ada→Ece ve Mert→Ece PATCH denemelerinde status=403 ve state_changed=false görüldü. Son denemenin hata kodu not_editable'dır: Mert okuyabilir, fakat düzenleyemez.

Her komut yeni bellek fixture'ı kurar. Kalıcı veri silme veya geri alma adımı gerekmez. Demo raporu yalnız bu süreçteki sonuçtur; Academy hesabının ilerlemesini değiştirmez.

## Testlerin kanıtı

**12 test geçti.** Matris testlerinin alt durumları ayrı kullanıcı/nesne kombinasyonlarını denetler. Her reddedilen yazmada bütün snapshot öncekiyle aynı kalır. İzinli yazmada yalnız hedef title değişir; başka nesneler ve güvenlik alanları korunur. Yanıtın UTF-8 bayt uzunluğu header ile eşleşir ve Türkçe karakter nedeniyle karakter sayısından farklı olduğu kontrol edilir.

Geliştirme sırasında `CONTENT_LENGTH=-1` ve `x` için uygulamadan 400 bekleyen ilk test hatalıydı: WSGI validator bu environment değerlerini uygulamayı çağırmadan reddetti. Test artık iki katmanı ayırır: bozuk WSGI environment için adapter reddi, geçerli environment içindeki kısa/bozuk body için uygulama 400'ü. Bu ayrım “API yanlış çalıştı” ile “API'ye ulaşılmadı” arasındaki farkı gösterir.

Yalnız negatif testler eklemek yeterli değildir. Kendi taslağına yazma ve manager'ın kendi tenant'ını okuması pozitif kontrol olarak kalır. Serializer'ın owner/tenant gibi gereksiz alanları döndürmediği de kontrol edilir.

## Kök neden ve karşı örnek

Şu zayıf politika kavramsal olarak eksiktir: “aktör bulunduysa nesneyi döndür”. Böyle bir karar kimlik doğrulamayı nesne izni yerine koyar. Düzeltme, nesne yüklendikten sonra tenant ve sahip/rol ilişkisini açıkça değerlendirmektir. Bu uygulamada zayıf sürüm çalıştırılmadı; karşı örnek politika açıklamasıdır. Gerçek gözlenen sonuçlar güvenli fixture'a aittir.

PATCH için yalnız `can_read` kullanmak da yetmez: manager okur ama düzenleyemez; yayımlanmış nesne okunur ama değişmez. `can_edit` bu farklı eylem sözleşmesini taşır. JSON alanlarını doğrudan nesnenin tüm özelliklerine atamak, erişim kontrolü geçse bile alan yetkisini bozabilir. Model yalnız title için `replace` yapar.

## Sınırlılıklar ve yeniden test

Bu proje authentication, token üretimi, rate limiting, CSRF, gerçek veritabanı transaction'ı veya dağıtık tutarlılık sağlamaz. Sabit fixture marker'ları üretim için uygun değildir. Bellek kilidi yalnız aynı nesnedeki eşzamanlı okumaları/yazmaları korur; çok süreçte ortak otorite değildir.

Yeni API sürümü, export route'u veya background job eklendiğinde aynı politika tablosu o yeni girişte yeniden uygulanmalıdır. Yeni alan için izin tasarlanmadan generic update yapmak yerine allowlist genişletme kararı görünür olmalıdır. Geçerli istekleri de kapsayan regresyon tablosu korunur.

## Alıştırmalar ve çözümler

1. Mert'in GET'i başarılıyken PATCH'i neden başarısızdır?
2. API 403 döndürdükten sonra snapshot değişse test ne söylemelidir?
3. owner alanını title ile birlikte göndermek neden title'ı da değiştirmez?
4. Bu testler proxy'nin raw path normalleştirmesini doğrular mı?

> **Success:** Açıklamalı cevaplar
> 1. Okuma ve düzenleme politikaları farklıdır; manager olmak sahiplik ve draft koşulunun yerine geçmez.
> 2. Ret yanıtına rağmen iş etkisi oluştuğu için güvenlik davranışı başarısızdır.
> 3. Şema bütün istek için önce doğrulanır; yasak alan bulunduğunda hiçbir yazma yapılmaz.
> 4. Hayır. Harness doğrudan PATH_INFO sağlar. Gerçek front-end/backend dönüşümleri başka bir deney gerektirir.

## Tam kaynaklar



### Uygulama


```python
"""Synthetic WSGI API for an explicit actor/tenant/object policy.

Runs only through the in-process harness. No HTTP server or client is provided.
Public FAKE_* markers are fixtures, not a real authentication implementation.
"""
from dataclasses import dataclass,replace
from http import HTTPStatus
from threading import Lock
import json,re

@dataclass(frozen=True)
class Actor:
    name:str
    tenant:str
    role:str

@dataclass(frozen=True)
class Report:
    id:str
    owner:str
    tenant:str
    state:str
    title:str

def can_read(actor,report):
    return actor.tenant==report.tenant and (actor.name==report.owner or actor.role=="manager")

def can_edit(actor,report):
    return actor.tenant==report.tenant and actor.name==report.owner and report.state=="draft"

def unique_object(pairs):
    value={}
    for key,item in pairs:
        if key in value:raise ValueError("Tekrarlı JSON alanı")
        value[key]=item
    return value

def reject_constant(value):
    raise ValueError("Standart dışı JSON sabiti")

class APIError(Exception):
    def __init__(self,status,code):
        self.status=status;self.code=code

class ReportsAPI:
    def __init__(self):
        self._actors={
            "FAKE_ECE":Actor("ece","mavi","member"),
            "FAKE_CAN":Actor("can","mavi","member"),
            "FAKE_MERT":Actor("mert","mavi","manager"),
            "FAKE_ADA":Actor("ada","yesil","manager"),
        }
        self._reports={r.id:r for r in (
            Report("ece-draft","ece","mavi","draft","Ece taslağı"),
            Report("can-draft","can","mavi","draft","Can taslağı"),
            Report("ece-published","ece","mavi","published","Ece yayını"),
            Report("ada-draft","ada","yesil","draft","Ada taslağı"),
        )}
        self._lock=Lock()

    def snapshot(self):
        with self._lock:return {key:report.__dict__.copy() for key,report in self._reports.items()}

    def body(self,environ):
        raw_length=environ.get("CONTENT_LENGTH","")
        if not re.fullmatch(r"[0-9]{1,6}",raw_length):raise APIError(400,"length")
        length=int(raw_length)
        if length>4096:raise APIError(413,"too_large")
        if environ.get("CONTENT_TYPE")!="application/json":raise APIError(415,"json_required")
        raw=environ["wsgi.input"].read(length)
        if len(raw)!=length:raise APIError(400,"short_body")
        try:
            data=json.loads(raw.decode("utf-8"),object_pairs_hook=unique_object,parse_constant=reject_constant)
        except (ValueError,UnicodeError,RecursionError):raise APIError(400,"invalid_json") from None
        if not isinstance(data,dict) or set(data)!={"title"}:raise APIError(400,"fields")
        title=data["title"]
        if not isinstance(title,str) or not 1<=len(title)<=80 or not title.strip():
            raise APIError(400,"title")
        if any(ord(c)<32 or ord(c)==127 or 0xD800<=ord(c)<=0xDFFF for c in title):
            raise APIError(400,"title")
        return title

    def dispatch(self,environ):
        authorization=environ.get("HTTP_AUTHORIZATION","")
        actor=self._actors.get(authorization.removeprefix("Bearer ")) if authorization.startswith("Bearer ") else None
        if actor is None:raise APIError(401,"unauthenticated")
        method=environ["REQUEST_METHOD"];path=environ.get("PATH_INFO","")
        if environ.get("QUERY_STRING"):raise APIError(400,"query_not_supported")
        if path=="/admin/summary":
            if method!="GET":raise APIError(405,"method")
            if actor.role!="manager":raise APIError(403,"forbidden")
            with self._lock:
                return {"tenant":actor.tenant,"reports":sum(r.tenant==actor.tenant for r in self._reports.values())}
        match=re.fullmatch(r"/reports/([a-z0-9-]{1,64})",path)
        if not match:raise APIError(404,"not_found")
        if method not in ("GET","PATCH"):raise APIError(405,"method")
        title=self.body(environ) if method=="PATCH" else None
        if method=="GET" and environ.get("CONTENT_LENGTH","0") not in ("","0"):
            raise APIError(400,"body_not_supported")
        with self._lock:
            report=self._reports.get(match[1])
            if report is None:raise APIError(404,"not_found")
            if not can_read(actor,report):raise APIError(403,"forbidden")
            if method=="PATCH":
                if not can_edit(actor,report):
                    raise APIError(409 if actor.name==report.owner and report.state!="draft" else 403,"not_editable")
                report=replace(report,title=title)
                self._reports[report.id]=report
            return {"id":report.id,"title":report.title,"state":report.state}

    def __call__(self,environ,start_response):
        try:status=200;data=self.dispatch(environ)
        except APIError as error:status=error.status;data={"error":error.code}
        body=json.dumps(data,ensure_ascii=False,separators=(",",":")).encode("utf-8")
        headers=[("Content-Type","application/json; charset=utf-8"),("Content-Length",str(len(body))),("Cache-Control","no-store")]
        if status==401:headers.append(("WWW-Authenticate",'Bearer realm="local-fixture"'))
        if status==405:headers.append(("Allow","GET" if environ.get("PATH_INFO")=="/admin/summary" else "GET, PATCH"))
        start_response(f"{status} {HTTPStatus(status).phrase}",headers)
        return [body]
```

### Süreç içi WSGI harness


```python
"""WSGI adapter: validates interface, returns bytes, opens no network socket."""
from dataclasses import dataclass
from io import BytesIO
from wsgiref.util import setup_testing_defaults
from wsgiref.validate import validator
import json

@dataclass(frozen=True)
class Response:
    status:int
    headers:dict
    body:bytes
    def json(self):return json.loads(self.body)

def request(app,method,path,token=None,data=None,*,raw=None,content_type="application/json",length=None,query=""):
    if raw is not None and data is not None:raise ValueError("raw veya data seç")
    body=raw if raw is not None else (json.dumps(data,ensure_ascii=False).encode("utf-8") if data is not None else b"")
    env={}
    setup_testing_defaults(env)
    env.update(REQUEST_METHOD=method,PATH_INFO=path,QUERY_STRING=query,
               CONTENT_LENGTH=str(len(body)) if length is None else length,
               CONTENT_TYPE=content_type,**{"wsgi.input":BytesIO(body)})
    if token is not None:env["HTTP_AUTHORIZATION"]="Bearer "+token
    response={}
    def start_response(status,headers,exc_info=None):
        response.update(status=int(status.split()[0]),headers=dict(headers))
        def write(chunk):raise AssertionError("Bu harness write callable desteklemez")
        return write
    iterable=validator(app)(env,start_response)
    try:result=b"".join(iterable)
    finally:
        if hasattr(iterable,"close"):iterable.close()
    if int(response["headers"]["Content-Length"])!=len(result):raise AssertionError("Yanıt uzunluğu")
    return Response(response["status"],response["headers"],result)
```

### Davranış testleri


```python
import unittest
from reports_api import ReportsAPI
from harness import request

class APITests(unittest.TestCase):
    def setUp(self):self.app=ReportsAPI()

    def test_read_matrix(self):
        cases=[
            (None,"ece-draft",401),("UNKNOWN","ece-draft",401),
            ("FAKE_ECE","ece-draft",200),("FAKE_CAN","can-draft",200),
            ("FAKE_ECE","can-draft",403),("FAKE_CAN","ece-draft",403),
            ("FAKE_MERT","ece-draft",200),("FAKE_MERT","can-draft",200),
            ("FAKE_ADA","ece-draft",403),("FAKE_MERT","ada-draft",403),
            ("FAKE_ADA","ada-draft",200),("FAKE_ECE","ece-published",200),
            ("FAKE_ECE","missing",404)]
        for token,oid,status in cases:
            with self.subTest(token=token,oid=oid):
                result=request(self.app,"GET","/reports/"+oid,token)
                self.assertEqual(result.status,status)
                if status!=200:self.assertEqual(set(result.json()),{"error"})
                else:self.assertEqual(result.json()["id"],oid)

    def test_write_matrix_and_side_effects(self):
        cases=[
            (None,"ece-draft",401),("FAKE_ECE","ece-draft",200),
            ("FAKE_ECE","can-draft",403),("FAKE_CAN","ece-draft",403),
            ("FAKE_ADA","ece-draft",403),("FAKE_MERT","ece-draft",403),
            ("FAKE_ECE","ece-published",409),("FAKE_ADA","ada-draft",200)]
        for token,oid,status in cases:
            with self.subTest(token=token,oid=oid):
                app=ReportsAPI();before=app.snapshot()
                result=request(app,"PATCH","/reports/"+oid,token,{"title":"YENİ"})
                self.assertEqual(result.status,status)
                after=app.snapshot()
                if status==200:
                    self.assertEqual(after[oid]["title"],"YENİ")
                    expected=before;expected[oid]["title"]="YENİ";self.assertEqual(after,expected)
                else:self.assertEqual(after,before)

    def test_vertical_and_tenant_summary(self):
        self.assertEqual(request(self.app,"GET","/admin/summary","FAKE_ECE").status,403)
        self.assertEqual(request(self.app,"GET","/admin/summary","FAKE_MERT").json(),{"tenant":"mavi","reports":3})
        self.assertEqual(request(self.app,"GET","/admin/summary","FAKE_ADA").json(),{"tenant":"yesil","reports":1})

    def test_unknown_privileged_fields_rejected(self):
        before=self.app.snapshot()
        for field in ("owner","tenant","state","role","id"):
            with self.subTest(field=field):
                r=request(self.app,"PATCH","/reports/ece-draft","FAKE_ECE",{"title":"Yeni",field:"changed"})
                self.assertEqual(r.status,400)
        self.assertEqual(self.app.snapshot(),before)

    def test_invalid_json_types_duplicates_and_unicode(self):
        before=self.app.snapshot()
        bodies=[b'[]',b'null',b'{"title":1}',b'{"title":NaN}',b'{"title":null}',b'{"title":""}',
                b'{"title":"a","title":"b"}',b'{"title":"\\ud800"}',b'{"title":"\\n"}',b'\xff',b'{']
        for raw in bodies:
            with self.subTest(raw=raw):
                r=request(self.app,"PATCH","/reports/ece-draft","FAKE_ECE",raw=raw)
                self.assertEqual(r.status,400)
        self.assertEqual(self.app.snapshot(),before)

    def test_size_length_content_type(self):
        before=self.app.snapshot()
        for options,expected in [
            ({"raw":b"x"*4097},413),
            ({"raw":b"{}","length":"10"},400),
            ({"raw":b"{}","content_type":"text/plain"},415),
        ]:
            with self.subTest(options=options):
                self.assertEqual(request(self.app,"PATCH","/reports/ece-draft","FAKE_ECE",**options).status,expected)
        self.assertEqual(self.app.snapshot(),before)

    def test_invalid_wsgi_environment_is_rejected_before_app(self):
        before=self.app.snapshot()
        for length,error in [("-1",AssertionError),("x",ValueError)]:
            with self.subTest(length=length),self.assertRaises(error):
                request(self.app,"PATCH","/reports/ece-draft","FAKE_ECE",raw=b"{}",length=length)
        self.assertEqual(self.app.snapshot(),before)

    def test_title_boundaries(self):
        for title,expected in [("a"*80,200),("a"*81,400),(" ",400),("Çalışma",200)]:
            with self.subTest(title=title):
                self.assertEqual(request(self.app,"PATCH","/reports/ece-draft","FAKE_ECE",{"title":title}).status,expected)

    def test_method_route_and_query(self):
        before=self.app.snapshot()
        r=request(self.app,"DELETE","/reports/ece-draft","FAKE_ECE")
        self.assertEqual(r.status,405);self.assertEqual(r.headers["Allow"],"GET, PATCH")
        self.assertEqual(request(self.app,"POST","/admin/summary","FAKE_MERT").status,405)
        self.assertEqual(request(self.app,"GET","/Reports/ece-draft","FAKE_ECE").status,404)
        self.assertEqual(request(self.app,"GET","/reports/ece-draft/","FAKE_ECE").status,404)
        self.assertEqual(request(self.app,"GET","/reports/ece-draft","FAKE_ECE",query="role=manager").status,400)
        self.assertEqual(request(self.app,"GET","/reports/ece-draft","FAKE_ECE",raw=b"body").status,400)
        self.assertEqual(self.app.snapshot(),before)

    def test_json_response_utf8_length_and_minimal_fields(self):
        r=request(self.app,"GET","/reports/ece-draft","FAKE_ECE")
        self.assertEqual(r.json()["title"],"Ece taslağı")
        self.assertEqual(int(r.headers["Content-Length"]),len(r.body))
        self.assertGreater(len(r.body),len(r.body.decode("utf-8")))
        self.assertEqual(r.headers["Cache-Control"],"no-store")
        self.assertEqual(set(r.json()),{"id","title","state"})

    def test_authentication_error_and_no_state_change(self):
        before=self.app.snapshot()
        r=request(self.app,"PATCH","/reports/ece-draft","UNKNOWN",{"title":"Yeni"})
        self.assertEqual(r.status,401);self.assertIn("WWW-Authenticate",r.headers)
        self.assertEqual(self.app.snapshot(),before)

    def test_snapshot_cannot_modify_authoritative_state(self):
        snapshot=self.app.snapshot();snapshot["ece-draft"]["tenant"]="yesil"
        self.assertEqual(self.app.snapshot()["ece-draft"]["tenant"],"mavi")

if __name__=="__main__":unittest.main(verbosity=2)
```

### Sentetik gösterim


```python
from reports_api import ReportsAPI
from harness import request
import json

def demo():
    app=ReportsAPI()
    rows=[]
    for token,oid in (("FAKE_ECE","ece-draft"),("FAKE_ECE","can-draft"),("FAKE_ADA","ece-draft"),("FAKE_MERT","ece-draft")):
        before=app.snapshot()
        result=request(app,"PATCH","/reports/"+oid,token,{"title":"LOCAL-MARKER"})
        rows.append({"actor_fixture":token,"object":oid,"status":result.status,
                     "body":result.json(),"state_changed":before!=app.snapshot()})
    return {"scope":"process içi WSGI, ağ yok","results":rows}

if __name__=="__main__":print(json.dumps(demo(),ensure_ascii=False,indent=2))
```

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [portswigger.net](https://portswigger.net/web-security/access-control)
- [docs.python.org](https://docs.python.org/3.14/library/wsgiref.html)
- [peps.python.org](https://peps.python.org/pep-3333/)
