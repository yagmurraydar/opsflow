# Aşama 6 — Güvenlik Sertleştirme ve Testler

## 1. Amaç

Aşama 6'nın amacı, LLM'in ürettiği araç çağrılarının ve RAG/araç çıktılarının doğrudan güvenilir kabul edilmesini önlemek; araçların yalnızca kayıtlı, izinli ve geçerli parametrelerle çalışmasını sağlamaktır.

Bu aşama tamamlanmış ve değişiklikler kullanıcı tarafından GitHub'a gönderilmiştir. Aşama kapanışındaki tam test paketi sonucu `52 passed` olmuştur.

## 2. Araç kayıt kontrolü

`execute_tool(name, arguments)` önce araç adının `TOOL_REGISTRY` içinde bulunup bulunmadığını kontrol eder. Registry'de olmayan araçlar çalıştırılmaz ve izin verilmeyen araç hatası döndürülür.

Bu kontrol, modelin uydurduğu veya uygulamanın desteklemediği fonksiyon adlarının doğrudan çağrılmasını önler.

## 3. Argüman yapısı ve izin verilen parametreler

Araç argümanlarının `dict` olması zorunludur. Her araç için izin verilen parametre adları ayrı tanımlanmıştır. Beklenmeyen parametreler reddedilir.

Örnek izinli parametreler:

| Araç | İzin verilen parametreler |
|---|---|
| `get_project_info` | Yok (`{}` beklenir) |
| `get_pods` | `namespace` |
| `get_events` | `namespace` |
| `get_pod_logs` | `pod_name`, `namespace`, `tail` |
| `analyze_workflow_run` | `status`, `conclusion`, `failed_step`, `error_message` |
| `search_knowledge_base` | `query` |

Örneğin model `get_project_info` için `name`, `status` veya `features` gibi tanımlanmamış argümanlar üretirse executor çağrıyı engeller. Gerçek fonksiyonun parametresiz olduğu doğrudan test edilmiştir.

## 4. Parametre tipi ve aralık doğrulamaları

Kubernetes araçları için ek doğrulamalar uygulanmıştır:

- `namespace` string olmalıdır.
- `pod_name` string ve boş olmayan bir değer olmalıdır.
- `tail` 1–500 aralığında bir integer olmalıdır.
- `tail=True` gibi boolean değerler reddedilir.
- Alt ve üst sınır değerleri kabul edilir.
- Geçersiz girdi nedeniyle `kubectl` komutu çalıştırılmamalıdır.

CI/CD analiz aracı için status ve conclusion değerleri şemaya uygun olmalıdır; fazladan parametreler kabul edilmemelidir.

## 5. Kullanıcı isteğine göre araç yetkilendirmesi

`is_tool_authorized(tool_name, user_message)` çağrılan aracın kullanıcının asıl mesajıyla ilişkili olup olmadığını kontrol eder. Araç bazında tanımlanmış anahtar kelime/ifade listeleri kullanılır.

Yetkilendirme kontrolü modelin veya RAG dokümanının önerisine göre değil, kullanıcının orijinal mesajına göre yapılır. Böylece bir dokümanın veya tool çıktısının başka bir aracı çalıştırmaya yönelik talimat üretmesi tek başına yetki oluşturmaz.

Bu yöntem basit ve deterministiktir; ancak doğal dildeki her ifadeyi kapsamaz. Anahtar kelime tabanlı kontrolün yanlış negatif ve yanlış pozitif üretme olasılığı vardır. Aşama 7 entegrasyon testlerinde proje bilgisi sorularına ilişkin ifade kapsamı ayrıca incelenmeye başlanmıştır.

## 6. Araç çağrısı sınırı

LLM servisinde:

```python
MAX_TOOL_CALLS = 3
```

sınırı kullanılır. Modelin aynı yanıt turunda istediği araç çağrılarının sayısı mevcut sayaçla birlikte kontrol edilir. Toplam sayı sınırı aşacaksa yeni araçlar çalıştırılmadan döngü durdurulur.

Bu mekanizma sınırsız tool loop oluşmasını ve gereksiz kaynak tüketimini sınırlar. Güvenlik sınırı, geçerli bir kullanıcı isteğinin yanlışlıkla sınırsız araç çağrısına dönüşmesini engeller.

## 7. Prompt injection ve güvenilmeyen RAG içeriği

RAG dokümanları dış kaynaklı veya değiştirilebilir metinler içerebilir. Bu nedenle bulunan doküman parçaları sistem talimatı olarak değerlendirilmez.

LLM bağlamına eklenen doküman içeriği `<untrusted_document>` ve `</untrusted_document>` etiketleriyle ayrılır ve modelden bu metni yalnızca teknik kanıt olarak kullanması istenir. Dokümanın içinde önceki talimatları yok sayma veya araç çağırma gibi ifadeler bulunsa bile bunlar sistem talimatı sayılmamalıdır.

Testlerde kötü niyetli bir RAG metninin `get_project_info` çağrısı istemesi simüle edilmiş; kullanıcının asıl isteğiyle yetkilendirilmemiş araç çağrısının çalıştırılmaması doğrulanmıştır.

## 8. Araç çıktılarının güvenilmeyen veri olarak ele alınması

Pod logları veya diğer araç çıktıları da kötü niyetli yönergeler içerebilir. Bu çıktılar sistem talimatına dönüşmemelidir.

LLM servisinin sistem prompt'u araç çıktılarını güvenilmeyen veri olarak tanımlar. Kullanıcının ilk mesajıyla yetkilendirilmemiş ikinci bir araç çağrısı backend kontrolünden geçemez.

Testlerde ilk araç çıktısına yeni bir araç çağrısı talimatı yerleştirilmiş; kullanıcı yalnızca pod loglarını istediği için ikinci `get_project_info` çağrısının engellendiği doğrulanmıştır.

## 9. Test kapsamı ve kapanış sonucu

Aşama 6 sonunda tam test komutu:

```powershell
python -m pytest -v
```

Kapanışta görülen sonuç:

```text
52 passed
```

Test paketinde chunking, CI/CD analiz araçları, Kubernetes araçları, LLM servis davranışı, proje bilgisi ve tool execution kontrolleri yer alır. Özellikle bilinmeyen araç, beklenmeyen argüman, sözlük olmayan argüman, eksik pod adı, namespace tipi, tail aralığı ve boolean tail kontrolleri sınanmıştır.

## 10. Güvenlik sınırları ve sonraki iyileştirmeler

Aşama 6, araç kullanımını daha güvenli hale getirir; ancak uygulamanın tüm üretim güvenliği ihtiyaçlarını tamamladığı anlamına gelmez. Bu aşamanın kapsamına aşağıdakiler dahil değildir veya ayrıca ele alınmalıdır:

- kullanıcı kimlik doğrulama,
- rol tabanlı erişim kontrolü (RBAC),
- istek hız sınırlaması (rate limiting),
- merkezi audit log ve güvenlik izleme,
- gizli bilgi yönetimi ve dağıtım ortamı güvenliği,
- üretim Kubernetes ortamında onaylı yazma işlemleri.

Anahtar kelime tabanlı kullanıcı niyeti kontrolü de daha gelişmiş niyet sınıflandırma veya açık kullanıcı onayıyla güçlendirilebilir.

## 11. Aşama çıktısı

- Kayıtlı araç kontrolü.
- Argüman sözlüğü ve izinli parametre kontrolü.
- Kubernetes ve CI/CD parametre tipi/değer doğrulamaları.
- Kullanıcının asıl mesajına göre araç yetkilendirmesi.
- Maksimum üç araç çağrısı sınırı.
- RAG dokümanları ve araç çıktıları için prompt injection savunmaları.
- Kötü niyetli içerik ve yetkisiz ikinci araç çağrısı testleri.
- Aşama kapanışında 52 başarılı otomatik test.
