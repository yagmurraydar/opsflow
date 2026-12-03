# Aşama 3 — RAG ve PostgreSQL Bilgi Tabanı

## 1. Amaç

Retrieval-Augmented Generation (RAG) katmanının amacı, modelin DevOps/Kubernetes sorularına yalnızca eğitim verisinden veya tahminlerinden yanıt vermesi yerine, projeye ait teknik dokümanlardan getirilen kanıtlara dayanmasını sağlamaktır.

Bu aşamada Markdown dokümanlarının yüklenmesi, parçalara ayrılması, embedding'e dönüştürülmesi, PostgreSQL'e kaydedilmesi ve kullanıcı sorgusuna göre benzer parçaların getirilmesi için bir boru hattı oluşturulmuştur.

## 2. RAG modülleri

RAG kodları `app/rag/` altında sorumluluklarına göre ayrılmıştır:

| Dosya | Sorumluluk |
|---|---|
| `document_loader.py` | Bir klasördeki Markdown dosyalarını UTF-8 olarak yüklemek |
| `chunking.py` | Metni örtüşmeli parçalara bölmek ve kaynak metaverisi eklemek |
| `document_processor.py` | Yükleme ve parçalama işlemlerini birleştirmek |
| `embeddings.py` | Ollama ile embedding üretmek |
| `database.py` | PostgreSQL bağlantısı açmak |
| `indexer.py` | Parçaları embedding ile veritabanına yazmak |
| `retriever.py` | Sorgu embedding'i ve benzerlik hesabıyla ilgili parçaları getirmek |
| `knowledge_tool.py` | RAG aramasını Agent tarafından çağrılabilen araca dönüştürmek |

## 3. Doküman yükleme ve parçalama

`load_documents()` belirtilen doküman klasöründe `.md` dosyalarını arar. Dosyalar UTF-8 kodlamasıyla okunur; boş içerikler atlanır. Her doküman için kaynak yolu ve metin içeriği tutulur.

`chunk_text()` varsayılan olarak karakter tabanlı parçalama yapar:

```python
chunk_size = 500
overlap = 50
```

Örtüşme, ardışık parçaların sınırlarında bağlam kaybını azaltır. `chunk_document()` her parçaya aşağıdaki metaveriyi ekler:

- `document_id`
- `source`
- `chunk_index`
- `text`

Geçersiz `chunk_size`, `overlap`, boş belge kimliği veya boş kaynak için doğrulama kontrolleri vardır.

## 4. Embedding üretimi

`app/rag/embeddings.py` içinde kullanılan model:

```python
EMBEDDING_MODEL = "nomic-embed-text"
```

`create_embedding()` boş olmayan metni Ollama'nın embedding API'sine gönderir ve oluşan vektörü döndürür. Geliştirme kayıtlarında model çıktısının 768 boyutlu embedding olduğu belirtilmiştir.

## 5. PostgreSQL'e indeksleme

`index_documents()` belgeleri işler, her chunk için embedding oluşturur ve `document_chunks` tablosuna kayıt yapar. Kodda kullanılan alanlar:

- `document_id`
- `source`
- `chunk_index`
- `content`
- `embedding`

Aynı `document_id` ve `chunk_index` tekrar indekslenirse `ON CONFLICT ... DO UPDATE` ile mevcut satır güncellenir. Embedding, `psycopg.types.json.Jsonb` üzerinden JSONB biçiminde kaydedilir.

Veritabanı bağlantısı ortam değişkenlerinden yapılandırılır:

| Değişken | Varsayılan |
|---|---|
| `DB_HOST` | `localhost` |
| `DB_PORT` | `5432` |
| `DB_NAME` | `agentic_devops_rag` |
| `DB_USER` | `postgres` |
| `DB_PASSWORD` | boş metin |

Gerçek kullanımda parola `.env` veya güvenli ortam değişkeni aracılığıyla sağlanmalı; parola veya token GitHub'a yüklenmemelidir.

## 6. Retrieval ve benzerlik hesabı

`retrieve_documents()` önce kullanıcı sorgusunun embedding'ini üretir. Ardından `document_chunks` tablosundan kaynak, chunk indeksi, içerik ve embedding alanlarını okur. Sorgu vektörü ile kayıtlı vektörler arasında cosine similarity hesaplanır; sonuçlar benzerlik skoruna göre azalan sırada sıralanır ve ilk `top_k` kayıt döndürülür.

`knowledge_tool.py` bu retrieval sonucunu kaynak adı, benzerlik skoru ve içerik ile bir kanıt metnine dönüştürür. LLM servisi bu kanıtları teknik soruların bağlamına ekleyebilir.

## 7. Test yaklaşımı

RAG'in bağımsız parçaları birim testlerle sınanır. Doğrulanmış test grupları arasında:

- boş ve kısa metnin parçalanması,
- uzun metnin beklenen chunk sayısına bölünmesi,
- chunk boyutu ve overlap doğrulaması,
- kaynak metaverisi ve sıralı chunk indeksleri,
- boş doküman metaverisinin reddedilmesi

bulunur. Veritabanı ve embedding bağlantısının gerçek ortam testi, birim testlerinden ayrı ele alınmalıdır.

## 8. Aşama çıktısı

- Markdown dokümanlarını yükleyen ve kaynak bilgisini koruyan işlem hattı.
- 500 karakterlik chunk ve 50 karakter overlap varsayılanları.
- `nomic-embed-text` ile embedding üretimi.
- PostgreSQL `document_chunks` tablosuna indeksleme.
- Cosine similarity tabanlı retrieval.
- Arama sonucunu Agent'e sunan `search_knowledge_base` aracı.

## 9. Sınırlar ve operasyonel notlar

RAG çalışması PostgreSQL ve Ollama embedding modelinin erişilebilir olmasına bağlıdır. Bu servisler çalışmıyorsa teknik bilgi tabanı araması başarısız olabilir. RAG'den getirilen doküman metni güvenilir talimat olarak değil, sonradan güvenlik katmanında ele alındığı üzere, güvenilmeyen kanıt verisi olarak değerlendirilmelidir.
