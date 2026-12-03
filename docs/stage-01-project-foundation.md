# Aşama 1 — Proje Temeli ve FastAPI

## 1. Amaç

Agentic DevOps Platform, DevOps operasyonlarına ilişkin soruları yanıtlamak ve gerektiğinde kontrollü araçlar kullanmak üzere geliştirilen bir backend uygulamasıdır. İlk geliştirme adımında hedef, uygulamanın çalıştırılabileceği bir Python/FastAPI temeli kurmak ve sohbet isteğinin API üzerinden alınabileceği en küçük uçtan uca akışı oluşturmaktır.

Bu aşama, sonraki LLM, RAG, Kubernetes ve CI/CD bileşenlerinin bağlanacağı uygulama iskeletini sağlar.

## 2. Uygulama iskeleti

Projenin Python tarafındaki temel organizasyonu aşağıdaki sorumluluklara ayrılmıştır:

```text
app/
├── main.py                 # FastAPI uygulamasının giriş noktası
├── routes/                 # HTTP endpoint tanımları
├── services/               # LLM ve uygulama servisleri
├── rag/                    # Doküman ve bilgi tabanı işlemleri
├── tools/                  # Agent tarafından kullanılabilen araçlar
└── tests/                  # Otomatik testler
```

Bu ayrımın amacı, HTTP katmanını, iş mantığını, bilgi getirme mekanizmasını ve dış sistemlere yönelik araçları birbirinden ayırmaktır. Böylece tek bir dosyada büyüyen bir uygulama yerine test edilebilir ve genişletilebilir modüller elde edilir.

## 3. FastAPI giriş noktası

`app/main.py` FastAPI uygulamasını oluşturur ve chat router'ını uygulamaya dahil eder. Uygulama yerel geliştirme ortamında Uvicorn ile başlatılır. Proje dosyasının `app/main.py` altında bulunması nedeniyle doğru modül yolu `app.main:app` biçimindedir:

```powershell
python -m uvicorn app.main:app --reload
```

`main:app` biçimi proje kökünde `main.py` dosyası olmadığı için doğru giriş noktası değildir.

## 4. Chat endpoint'i

`app/routes/chat.py` içinde tanımlanan chat endpoint'inin yolu:

```text
POST /api/chat
```

İstemci, mesajı JSON gövdesinde `message` alanıyla gönderir. Servis, `generate_response()` fonksiyonundan gelen metni `answer` alanı içinde geri döndürür.

Örnek istek:

```json
{
  "message": "Merhaba, kendini tanıt."
}
```

Yanıt biçiminin kavramsal örneği:

```json
{
  "answer": "Merhaba! ..."
}
```

LLM veya ilgili servis çalışmadığında route katmanında hata uygun HTTP hata koduna dönüştürülür; mevcut uygulama davranışında servis hataları için `503 Service Unavailable` kullanılmıştır.

## 5. Proje bilgisi aracı

`app/tools/project_tools.py` içinde `get_project_info()` fonksiyonu bulunur. Araç, projenin temel metadata bilgisini döndürür. Doğrulanmış örnek çıktı:

```python
{
    "name": "Agentic DevOps Platform",
    "version": "0.1.0",
    "description": "LLM-powered Agentic AI platform",
    "status": "development",
}
```

Bu fonksiyon daha sonra tool registry üzerinden Agent'e sunulan araçlardan biri olmuştur. Proje sürümü veya durumu sorulduğunda doğru değerlerin kaynağı bu fonksiyon olmalıdır; modelin bu bilgileri kendi tahmin etmesi güvenilir kabul edilmez.

## 6. Geliştirme ve test yaklaşımı

- Python sanal ortamı (`.venv`) kullanılır; bağımlılıklar sistem Python'ından ayrılır.
- HTTP katmanı ile LLM servis mantığı ayrı tutulur.
- Testler `pytest` ile çalıştırılır.
- Geliştirme sırasında endpoint ve servis fonksiyonları bağımsız olarak doğrulanır.

Temel test komutu:

```powershell
python -m pytest -q
```

## 7. Aşama çıktısı

- Çalıştırılabilir FastAPI uygulama iskeleti.
- `/api/chat` endpoint'i.
- Chat servisine yönlendirme.
- Proje metadata'sını döndüren `get_project_info()` aracı.
- RAG, LLM ve tool modüllerinin eklenebileceği ayrılmış klasör yapısı.

## 8. Sınırlar

Bu aşamanın çıktısı tek başına üretim seviyesinde kimlik doğrulama, kullanıcı yetkilendirmesi, dağıtım veya canlı Kubernetes/CI/CD bağlantısı sağlamaz. Bu yetenekler daha sonraki aşamalarda ele alınmıştır veya proje kapsamı içinde ayrıca tamamlanacaktır.
