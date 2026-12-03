# Aşama 2 — Yerel LLM ve Ollama Entegrasyonu

## 1. Amaç

Bu aşamanın amacı, sohbet endpoint'inin sabit yanıtlar üretmesi yerine bir dil modelinden yanıt alabilmesini sağlamaktır. Projede ücretli bir bulut LLM API'sine bağımlı olmamak ve geliştirme ortamında yerel çalışabilmek için Ollama tercih edilmiştir.

## 2. Model ve çalışma biçimi

Uygulamanın LLM servisinde kullanılan model adı:

```python
MODEL_NAME = "qwen3:0.6b"
```

Model Ollama üzerinden yerel olarak çalıştırılır ve Python tarafında `ollama` istemci paketi kullanılır. Sohbet istekleri `ollama.chat()` çağrısı üzerinden modele gönderilir. Model yanıtı `response.message` içinden alınır.

Geliştirme ortamında kurulu modeller:

- `qwen3:0.6b` — sohbet ve araç çağrısı için kullanılan küçük dil modeli.
- `nomic-embed-text` — RAG aşamasında metin embedding'i üretmek için kullanılan model.

Bu dokümanda model boyutu ve sürümler, geliştirme sırasında gözlenen yerel kurulumun anlık görüntüsüdür; başka bir ortamda aynı modellerin ayrıca kurulması gerekir.

## 3. LLM servis katmanı

`app/services/llm_service.py` model ile uygulama arasındaki bağlantıyı yönetir. Temel sorumlulukları:

1. Sistem mesajını ve kullanıcı mesajını konuşma geçmişine eklemek.
2. Gerekli olduğunda RAG kanıtını bağlama eklemek.
3. Ollama'dan yanıt istemek.
4. Model araç çağrısı ürettiyse bunu sonraki aşamalarda tanımlanan araç yürütme mekanizmasına aktarmak.
5. Nihai metin yanıtını chat route'una döndürmek.

Model davranışını yönlendirmek için `SYSTEM_PROMPT` kullanılır. Prompt; Türkçe ve anlaşılır cevap verme, teknik sorularda sağlanan kanıtlara dayanma ve kanıtta olmayan bilgileri uydurmama gibi kuralları içerir. Güvenlik talimatlarının ayrıntılı güçlendirilmesi Aşama 6'da yapılmıştır.

## 4. API'den modele uçtan uca çağrı

Entegrasyon doğrulamasında şu yol izlenir:

```text
İstemci
  → POST /api/chat
  → generate_response(message)
  → ollama.chat(model=MODEL_NAME, messages=...)
  → model cevabı
  → {"answer": ...}
```

Geliştirme sırasında `ollama run qwen3:0.6b` komutuyla modelin terminalden yanıt üretebildiği, ardından FastAPI üzerinden `/api/chat` çağrısıyla aynı servisin kullanılabildiği kontrol edilmiştir. HTTP isteğinin `200 OK` dönmesi, API yolunun çalıştığını gösterir; tek başına yanıtın teknik olarak doğru olduğunu veya aracın kullanıldığını kanıtlamaz.

## 5. Kaynak kısıtları ve model seçiminin gerekçesi

Yerel model kullanımı, ücretli API anahtarı gerektirmeden geliştirme ve test yapmayı sağlar. Bununla birlikte küçük bir modelin:

- karmaşık talimatları tutarlı takip etmesi,
- Türkçe yanıt kalitesini koruması,
- doğru aracı seçmesi,
- araç parametrelerini şemaya uygun üretmesi

her zaman garanti değildir.

Gerçek entegrasyon testlerinde Qwen3 0.6B'nin bazı proje bilgisi sorularında araç çağırmak yerine tahmini sürüm (`1.0.0`) ve durum bilgisi üretmesi gözlenmiştir. Bu nedenle API'den yanıt alınması, Agent davranışının doğruluğuyla aynı şey olarak değerlendirilmemiştir. Bu bulgu sonraki entegrasyon doğrulama çalışmalarında ele alınmaktadır.

## 6. Hata yönetimi ve gözlemlenebilirlik

Ollama isteği beklenirken ve yanıt alındığında servis logları üretilir. `ollama.ResponseError` ayrı yakalanır ve loglanır; beklenmeyen hatalar da loglanıp üst katmana yükseltilir. Geliştirme sırasında `INFO` seviyesindeki kayıtların görünmesi için logger yapılandırması kontrol edilmiştir.

Araç kullanımını doğrulamak için özellikle `tool_calls` sayısını ve çağrılan araç adını loglamak önemlidir. Uvicorn'un normal HTTP access logları, LLM içindeki araç çağrılarını tek başına göstermez.

## 7. Aşama çıktısı

- Ollama ile yerel model bağlantısı.
- `qwen3:0.6b` üzerinden sohbet yanıtı üretimi.
- LLM servis katmanının FastAPI chat endpoint'ine bağlanması.
- Sistem prompt'u ve hata loglarının başlangıç yapısı.
- Yerel modelin yetenek ve sınırlamalarına ilişkin test gözlemleri.

## 8. Sınırlar

Yerel model entegrasyonu, modelin her soruda doğru araç seçmesini veya her yanıtın olgusal olarak doğru olmasını garanti etmez. Bu yüzden RAG kanıtları, backend araç doğrulaması, yetkilendirme ve testler ayrı katmanlar olarak tasarlanmıştır.
