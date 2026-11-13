---
id: ps-ap01
title: Sentetik HTTP ve Encoding İnceleme Defteri
tur: uygulama
seviye: orta
on_kosullar:
- PF01
- PF02
kaynaklar:
- https://www.rfc-editor.org/rfc/rfc9112.html
- https://portswigger.net/web-security/essential-skills/obfuscating-attacks-using-encodings
- https://docs.python.org/3/library/urllib.parse.html
- https://docs.python.org/3/library/html.html
- https://docs.python.org/3/library/json.html
kaynak_kontrol_tarihi: '2026-10-30'
urun_surumu: null
edition: null
kaynak_notundaki_gecmis_dogrulama: yerelde doğrulandı
---

> **Yayın notu:** Bağımsız Türkçe öğrenme notudur. Kaynak açıklaması, geçmiş yerel örnek ve gerçek lab sonucu farklıdır; bu yayında canlı lab doğrulanmadı. Ayrı proje/kanıt dosyaları dağıtılmıyor.

**Ön koşullar:** [PF01](../temeller/ps-pf01.md), [PF02](../temeller/ps-pf02.md)

**Seviye:** orta  
**Kaynak kontrol tarihi:** 2026-10-30  
**Kaynak notundaki geçmiş doğrulama:** yerelde doğrulandı  

# Sentetik HTTP ve Encoding İnceleme Defteri

## Problem ve öğrenme sözleşmesi

Düz metinde “aynı” görünen iki isteğin neden aynı baytları veya parametreleri temsil etmediğini ölç. Bu proje kasa için özgün tasarlanmıştır. Sentetik veri ve saf fonksiyonlar kullanır; socket, HTTP istemcisi, subprocess veya tarayıcı çalıştırmaz. Ağ istek sayısı sıfırdır. Canlı lab çözümü veya Burp içinde doğrulama iddiası yoktur.

Ön koşullar PF01 ve PF02. Python 3.14.8 ile çalıştırıldı; üçüncü taraf bağımlılık gerektirmez. Python temelleri için Python Ana Harita (bu derleme dışında).

## Bileşenler ve sınırlar

- `make_request` örnek mesajı üretir; Content-Length body bytes üzerinden hesaplanır, satır sonu içeren alanlar reddedilir.
- `inspect_request` tek mesajı inceler; başlıklar tuple listesinde korunur. 64 KiB toplam/16 KiB header sınırı var.
- `query_pairs` yinelenen ve boş değerleri korur; en fazla 50 alan.
- `decoding_trace` bir ve iki dönüşümü ayrı verir; otomatik decode-until-stable yoktur.
- Testler sonuç beklentisini kontrol eder; başarı yalnız programın hata vermemesi değildir.

Bu bir üretim HTTP parser'ı değildir: yalnız ASCII origin-form request line, tek dolu Host ve sıfır/tek Content-Length içeren HTTP/1.1 fixture'ları. Transfer-Encoding, duplicate Content-Length ve folding reddedilir. Standartta izinli olabilecek bazı mesajların bu eğitim altkümesinde reddedilmesi, o mesajların evrensel olarak yasak olduğu anlamına gelmez. Host değeri DNS/TLS doğrulaması yapılmaz; zaten ağ erişimi yoktur.

## Çalıştırma

Herhangi bir çalışma dizininden, fish uyumlu:

> **Yayın dışında bırakılan kaynak bloğu:** Bu 2 satırlık yerel kaynak/çalıştırma/test bloğu kişisel çalışma dizinlerine bağlıydı. Yalnız yol metni değil, bloğun tamamı çıkarıldı. Ayrı proje ve test kaynakları bu sürümde dağıtılmıyor; bu bölüm tek başına çalıştırılabilir bir paket değildir.

Gözlenen temel çıktı: body_characters=5, body_bytes=6; query_pairs iki tag değerini korur; `%2541` bir adımda `%41`, iki adımda `A` olur; HTML→percent ile percent→HTML farklı sonuç verir. Tam JSON program tarafından üretilir, elle yazılmış terminal çıktısı değildir.

## Test ve hata analizi

2026-10-30 yerel koşusu: **14 test geçti**. Gövde uzunluğunu karakter sayısı olan5 ile değiştirince MessageError; üreticiye content_type içinde CRLF ekleyince MessageError. GET yanında gövdeyi inceleyen test yalnız framing kontrolüdür; HTTP yönteminin uygulama semantiğini doğrulamaz.

Bozuk header, ikinci Host, eksik/yanlış Content-Length, desteklenmeyen Transfer-Encoding, fazla kaynak kullanımı ve encoding sırası ayrı test edilir. Programın bir mesajı kabul etmesi; authorization, SQL, XSS veya sunucu güvenliği hakkında bulgu oluşturmaz.

## Geliştirme alıştırmaları

1. Yeni bir çok baytlı karakter seç ve uzunluğu el hesabıyla tahmin et; beklenen değeri testte yaz.
2. Query listesini ilk-değer ve son-değer sözlüğüne ayrı dönüştür; hangi uygulama sözleşmesinin değiştiğini açıkla.
3. JSON percent dönüşümünü bilinçli ikinci aşama yap; tüketen bağlam olmadığı sürece bunun güvenlik etkisi sayılmayacağını raporla.
4. Girdilerin tamamını urllib'ye bırakınca neden güvenlik politikasının kendiliğinden oluşmadığını bir negatif örnekle göster.

> **Success:** Çözüm yaklaşımı
> Her alıştırmada önce sabit girdi ve beklenen ara temsilleri yaz. Yalnız son çıktıyı kıyaslamak, yanlış sıranın bazı girdilerde aynı görünmesi nedeniyle hatayı kaçırır. İkinci alıştırmada duplicate bilgisi kaybolduğunu açıkça kaydet; dördüncüde biçimsel parse başarısı ile izinli scheme/host/path kararı farklı kontrollerdir.

## Tam kaynaklar


```python
"""Ağ kullanmayan, dar HTTP/1.1 fixture inceleyicisi."""
from dataclasses import dataclass
from urllib.parse import parse_qsl, unquote, urlsplit
import html
import json
import re

MAX_MESSAGE=65536
MAX_HEAD=16384
TOKEN=re.compile(rb"[!#$%&'*+.^_\x60|~0-9A-Za-z-]+")

class MessageError(ValueError):
    pass

@dataclass(frozen=True)
class Request:
    method: str
    target: str
    headers: tuple[tuple[str,str],...]
    body: bytes

    def values(self,name):
        return tuple(v for k,v in self.headers if k==name.lower())

def inspect_request(raw:bytes)->Request:
    if not isinstance(raw,bytes):
        raise TypeError("Mesaj bytes olmalı")
    if len(raw)>MAX_MESSAGE:
        raise MessageError("65536 bayt mesaj sınırı")
    boundary=raw.find(b"\r\n\r\n")
    if boundary<0 or boundary>MAX_HEAD:
        raise MessageError("CRLF ayırıcı yok veya header sınırı aşıldı")
    head,body=raw[:boundary],raw[boundary+4:]
    if b"\r" in head.replace(b"\r\n",b"") or b"\n" in head.replace(b"\r\n",b""):
        raise MessageError("Bu fixture bare CR/LF kabul etmez")
    lines=head.split(b"\r\n")
    parts=lines[0].split(b" ")
    if len(parts)!=3 or parts[2]!=b"HTTP/1.1":
        raise MessageError("Yalnız üç alanlı HTTP/1.1 request line")
    method,target,_=parts
    if not re.fullmatch(rb"[A-Z]+",method):
        raise MessageError("Bu fixture yalnız büyük harfli yöntem kabul eder")
    if not target.startswith(b"/") or any(c<33 or c>126 for c in target) or b"#" in target:
        raise MessageError("Yalnız ASCII origin-form; fragment yok")
    headers=[]
    for line in lines[1:]:
        name,separator,value=line.partition(b":")
        if not separator or not TOKEN.fullmatch(name):
            raise MessageError("Header adı geçersiz; folding kabul edilmez")
        if any(c<32 and c!=9 or c==127 for c in value):
            raise MessageError("Header değerinde kontrol baytı")
        headers.append((name.decode("ascii").lower(),value.strip(b" \t").decode("latin-1")))
    request=Request(method.decode(),target.decode(),tuple(headers),body)
    hosts=request.values("host")
    if len(hosts)!=1 or not hosts[0]:
        raise MessageError("Tek dolu Host gerekli")
    if request.values("transfer-encoding"):
        raise MessageError("Transfer-Encoding bu dar örnekte desteklenmiyor")
    lengths=request.values("content-length")
    if len(lengths)>1:
        raise MessageError("Bu fixture yinelenen Content-Length reddeder")
    if lengths:
        if not re.fullmatch(r"[0-9]{1,8}",lengths[0]):
            raise MessageError("Content-Length ondalık uzunluk olmalı")
        if int(lengths[0])!=len(body):
            raise MessageError("Gövde bayt uzunluğu Content-Length ile eşleşmiyor")
    elif body:
        raise MessageError("Gövde için bu fixture Content-Length ister")
    return request

def make_request(method:str,target:str,body:bytes=b"",content_type:str="application/octet-stream")->bytes:
    if any("\r" in x or "\n" in x for x in (method,target,content_type)):
        raise MessageError("Mesaj üreticisinde satır sonu kabul edilmez")
    head=f"{method} {target} HTTP/1.1\r\nHost: example.test\r\nContent-Type: {content_type}\r\nContent-Length: {len(body)}\r\n\r\n".encode("ascii")
    message=head+body
    inspect_request(message)
    return message

def query_pairs(target:str):
    return parse_qsl(urlsplit(target).query,keep_blank_values=True,strict_parsing=True,max_num_fields=50,encoding="utf-8",errors="strict")

def decoding_trace(value:str):
    """Her satır bir dönüşümdür; otomatik decode-until-stable yoktur."""
    once=unquote(value,encoding="utf-8",errors="strict")
    twice=unquote(once,encoding="utf-8",errors="strict")
    return {"raw":value,"percent_once":once,"percent_twice":twice,"html_of_raw":html.unescape(value)}

def demo():
    body="not=İ".encode("utf-8")
    message=make_request("POST","/notes?tag=a&tag=b",body,"text/plain; charset=utf-8")
    parsed=inspect_request(message)
    return {
        "method":parsed.method,
        "body_characters":len(body.decode("utf-8")),
        "body_bytes":len(parsed.body),
        "query_pairs":query_pairs(parsed.target),
        "decode":decoding_trace("%2541"),
        "html_then_percent":unquote(html.unescape("&#37;41")),
        "percent_then_html":html.unescape(unquote("&#37;41")),
        "network_requests":0,
    }

if __name__=="__main__":
    print(json.dumps(demo(),ensure_ascii=False,indent=2))
```

### Davranış testleri


```python
import html
import json
import unittest
from urllib.parse import unquote, unquote_plus
from messages import *

class MessageTests(unittest.TestCase):
    def test_utf8_length_is_bytes(self):
        body="not=İ".encode()
        req=inspect_request(make_request("POST","/notes",body))
        self.assertEqual(len(body),6)
        self.assertEqual(req.values("content-length"),("6",))
        self.assertEqual(len(body.decode()),5)

    def test_wrong_character_length_rejected(self):
        message=make_request("POST","/notes","not=İ".encode())
        with self.assertRaisesRegex(MessageError,"bayt"):
            inspect_request(message.replace(b"Length: 6",b"Length: 5"))

    def test_query_duplicates_preserved(self):
        self.assertEqual(query_pairs("/q?tag=a&tag=b&empty="),[("tag","a"),("tag","b"),("empty","")])

    def test_encoded_delimiter_keeps_one_value(self):
        self.assertEqual(query_pairs("/q?text=A%26B&mode=1"),[("text","A&B"),("mode","1")])

    def test_plus_depends_on_parser(self):
        self.assertEqual(unquote("A+B"),"A+B")
        self.assertEqual(unquote_plus("A+B"),"A B")
        self.assertEqual(query_pairs("/q?x=A%2BB"),[("x","A+B")])

    def test_decode_order_is_not_commutative(self):
        v="&#37;41"
        self.assertEqual(unquote(html.unescape(v)),"A")
        self.assertEqual(html.unescape(unquote(v)),"%41")

    def test_two_decodes_are_two_steps(self):
        self.assertEqual(decoding_trace("%2541")["percent_once"],"%41")
        self.assertEqual(decoding_trace("%2541")["percent_twice"],"A")

    def test_json_escape_is_not_percent_decode(self):
        self.assertEqual(json.loads(r'{"label":"\u0041"}')["label"],"A")
        self.assertEqual(json.loads('{"label":"%41"}')["label"],"%41")

    def test_framing_not_method_semantics(self):
        req=inspect_request(make_request("GET","/inspect",b"x"))
        self.assertEqual(req.body,b"x")

    def test_empty_body_and_header_case(self):
        req=inspect_request(b"GET / HTTP/1.1\r\nhOsT: example.test\r\n\r\n")
        self.assertEqual(req.body,b"")
        self.assertEqual(req.values("HOST"),("example.test",))

    def test_ambiguous_or_unsupported_framing(self):
        cases=[
          b"GET / HTTP/1.1\r\nHost: example.test\r\nContent-Length: 0\r\nContent-Length: 0\r\n\r\n",
          b"GET / HTTP/1.1\r\nHost: example.test\r\nTransfer-Encoding: chunked\r\n\r\n0\r\n\r\n",
          b"GET / HTTP/1.1\r\nHost: example.test\r\nContent-Length: +1\r\n\r\nx",
          b"GET / HTTP/1.1\r\nHost: example.test\r\n\r\nx",
        ]
        for case in cases:
            with self.subTest(case=case):
                with self.assertRaises(MessageError):inspect_request(case)

    def test_malformed_headers_and_targets(self):
        for case in [
            b"GET / HTTP/1.1\nHost: example.test\n\n",
            b"GET / HTTP/1.1\r\nHost : example.test\r\n\r\n",
            b"GET / HTTP/1.1\r\nHost: example.test\r\n Host: x\r\n\r\n",
            b"GET / HTTP/1.1\r\nHost: example.test\r\nHost: x\r\n\r\n",
            b"GET /#client HTTP/1.1\r\nHost: example.test\r\n\r\n",
            b"GET / HTTP/1.1\r\nHost: example.test\r\nX: \x00\r\n\r\n",
        ]:
            with self.subTest(case=case):
                with self.assertRaises(MessageError):inspect_request(case)

    def test_resource_limits(self):
        with self.assertRaises(MessageError):inspect_request(b"x"*65537)
        with self.assertRaises(MessageError):inspect_request(b"GET / HTTP/1.1\r\nHost: "+b"a"*16384+b"\r\n\r\n")
        with self.assertRaises(ValueError):query_pairs("/q?"+"&".join("x=a" for _ in range(51)))

    def test_builder_rejects_header_injection(self):
        with self.assertRaises(MessageError):
            make_request("POST","/notes",b"x","text/plain\r\nX-Extra: value")

if __name__=="__main__":unittest.main(verbosity=2)
```

## Kaynaklar

Python urllib/html/json belgeleri yardımcı fonksiyonların sözleşmeleri; RFC 9112 mesaj biçiminin normatif referansıdır. PortSwigger encoding kaynağı öğrenme motivasyonudur. Kodlar bu kasa için özgündür.

## Gezinme

[Ana harita](../../README.md) · [Öğrenme yolları](../../BASLANGIC.md) · [Doğrulama ve açıklar](../../KAPSAM.md)


## Kaynak bağlantıları

- [www.rfc-editor.org](https://www.rfc-editor.org/rfc/rfc9112.html)
- [portswigger.net](https://portswigger.net/web-security/essential-skills/obfuscating-attacks-using-encodings)
- [docs.python.org](https://docs.python.org/3/library/urllib.parse.html)
- [docs.python.org](https://docs.python.org/3/library/html.html)
- [docs.python.org](https://docs.python.org/3/library/json.html)
