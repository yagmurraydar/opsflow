# Aşama 5 — CI/CD Analizi ve Agent Araç Akışı

## 1. Amaç

Bu aşamada Agent'in sadece serbest metin yanıtı vermesinden öteye geçerek, kullanıcı isteğiyle ilgili araçları seçebilmesi ve araç sonuçlarını konuşmaya dahil edebilmesi hedeflenmiştir. Ayrıca CI/CD workflow yürütme sonucunu yorumlayabilen, fakat gerçek pipeline üzerinde değişiklik yapmayan bir analiz aracı eklenmiştir.

## 2. CI/CD workflow analiz aracı

`app/tools/cicd_tools.py` içindeki `analyze_workflow_run()` aracı, workflow durumunu ve sağlanan sonuç bilgilerini değerlendirir. Şema aşağıdaki alanları kapsar:

| Alan | Açıklama |
|---|---|
| `status` | `queued`, `in_progress` veya `completed` |
| `conclusion` | Tamamlanmış workflow için `success`, `failure`, `cancelled`, `timed_out`, `action_required`, `skipped`, `neutral` veya `null` |
| `failed_step` | Biliniyorsa başarısız adımın adı |
| `error_message` | Biliniyorsa hata mesajı |

Araç açıklaması, gerçek CI/CD sisteminde değişiklik yapmadığını açıkça belirtir. Bu nedenle araç, kendisine verilen workflow durumunu analiz eder; mevcut kod kayıtları tek başına GitHub Actions API'sine bağlanıp gerçek workflow verisini otomatik çektiğini veya deployment yaptığını göstermez.

## 3. Tool registry ve şemalar

LLM servisinde araçlar iki ayrı yapıyla yönetilir:

- `TOOL_REGISTRY`: Araç adını çalıştırılabilir Python fonksiyonuna eşler.
- `TOOL_SCHEMAS`: Modelin hangi aracı, hangi açıklama ve parametrelerle çağırabileceğini tanımlar.

Kullanılan araç adları:

- `get_project_info`
- `search_knowledge_base`
- `get_pods`
- `get_events`
- `get_pod_logs`
- `analyze_workflow_run`

Bu ayrım, modele araçların arayüzünü sunarken gerçek fonksiyonların backend tarafında kontrollü biçimde yürütülmesini sağlar.

## 4. Araç çağırma döngüsü

`generate_response()` genel olarak şu akışı uygular:

1. Sistem mesajı oluşturulur.
2. Gerekli teknik sorularda RAG kanıtı alınır ve bağlama eklenir.
3. Kullanıcının asıl mesajı eklenir.
4. Mesajlar ve araç şemaları Ollama `chat` çağrısına gönderilir.
5. Model normal yanıt üretirse yanıt döndürülür.
6. Model `tool_calls` üretirse araç adı ve argümanları okunur.
7. Araç yürütme katmanı çağrılır.
8. Araç sonucu `role="tool"` mesajı olarak konuşma geçmişine eklenir.
9. Modelden araç sonucunu dikkate alan son yanıt istenir.

Bu döngü, modeli tool kullanan bir Agent akışına bağlar. Modelin araç çağrısı istemesi ile aracın gerçekten çalıştırılması farklı aşamalardır; testler bu iki davranışı ayrı ayrı kontrol etmelidir.

## 5. Tool executor

`execute_tool()` araç yürütme için ortak giriş noktasıdır. Araç registry'de kayıtlı değilse reddedilir. Parametrelerin sözlük biçiminde olması beklenir. Araç bazında izin verilen parametre adları kontrol edilir ve uygun fonksiyon çağrılır.

Bu aşama, araç çağırma mimarisinin temelini sağlar. Aşama 6'da bu katman daha kapsamlı tip, aralık, yetkilendirme ve kötüye kullanım kontrolleriyle güçlendirilmiştir.

## 6. CI/CD testleri

`app/tests/test_cicd_tools.py` içinde aşağıdaki durumlar test edilmiştir:

- başarılı workflow,
- başarısız workflow,
- devam eden workflow,
- geçersiz status,
- tamamlanmış workflow için conclusion zorunluluğu,
- devam eden workflow için conclusion verilmemesi,
- `failed_step` alanının metin olması.

Bu testler analiz fonksiyonunun verilen workflow durumlarını tutarlı ele almasını doğrular; canlı GitHub Actions bağlantısını doğrulamaz.

## 7. Aşama çıktısı

- CI/CD workflow durumunu analiz eden araç.
- Model için tool schema tanımları.
- Backend tool registry.
- Modelin tool call çıktısını alıp executor üzerinden çalıştıran Agent döngüsü.
- Araç sonucunu modele geri ileten konuşma akışı.
- CI/CD senaryoları için otomatik testler.

## 8. Sınırlar

Modelin her durumda doğru aracı seçmesi garanti değildir. Özellikle küçük yerel modellerde `tool_calls` boş gelebilir veya parametre şeması dışında argümanlar üretilebilir. Bu nedenle model çıktısı hiçbir zaman tek başına güvenilir kabul edilmemeli; backend doğrulaması zorunlu tutulmalıdır. Aşama 6 bu ihtiyaca yönelik güvenlik katmanlarını güçlendirmiştir.
