# Aşama 4 — Kubernetes Salt-Okunur Araçları

## 1. Amaç

Bu aşamada Agent'in Kubernetes ortamından operasyonel bilgi okuyabilmesi için araçlar oluşturulmuştur. Tasarım ilkesi, ilk sürümde cluster üzerinde değişiklik yapmaktan kaçınmak ve yalnızca gözlem/inceleme amaçlı komutları desteklemektir.

## 2. Araç modülü

Kubernetes araçları `app/tools/kubernetes_tools.py` içinde yer alır. Uygulamadaki ana araçlar:

| Araç | İşlev |
|---|---|
| `get_pods` | Belirtilen namespace içindeki pod listesini okur |
| `get_events` | Belirtilen namespace içindeki Kubernetes event kayıtlarını okur |
| `get_pod_logs` | Bir pod'un son log satırlarını okur |

Bu araçlar Agent tool registry'ye eklenir ve LLM servisindeki tool schema üzerinden modele sunulur.

## 3. Salt-okunur yaklaşım

Araçların görevi Kubernetes durumunu gözlemlemektir. Pod silme, deployment güncelleme, rollout başlatma veya cluster kaynağı değiştirme gibi yazma işlemleri bu araçların kapsamında değildir.

Bu kararın amacı, Agent'in ilk sürümünde yanlış veya kötü niyetli bir model çıktısının altyapı üzerinde doğrudan değişiklik yapma riskini azaltmaktır. İleride yazma işlemi eklenecekse ayrı yetkilendirme, onay, audit ve güvenlik tasarımı gerektirir.

## 4. Parametreler ve varsayılanlar

- `namespace` parametresi string olmalıdır; belirtilmediğinde `default` namespace kullanılır.
- `get_pod_logs` için `pod_name` zorunludur ve boş olamaz.
- `tail` log satırı sayısı için kullanılır; varsayılan değer 100, kabul edilen aralık 1–500'dür.
- Boole değeri Python'da `int` alt türü olduğu için `tail=True` gibi girdiler ayrıca reddedilir.

Parametreler araç çalıştırılmadan önce doğrulanır. Geçersiz namespace, pod adı veya tail değeri için `kubectl` komutunun hiç çalıştırılmaması testlerle kontrol edilmiştir.

## 5. Hata yönetimi

Kubernetes API'ye bağlanılamaması, kube context bulunmaması, komut zaman aşımı veya namespace/pod bulunamaması gibi durumlar araç katmanında hata sonucu olarak ele alınır. Bir cluster'ın yerelde yapılandırılmamış olması, tek başına Kubernetes aracının kodunun hatalı olduğunu göstermez; gerçek entegrasyon testi için erişilebilir bir cluster ve geçerli kube context gerekir.

## 6. Doğrulama

`app/tests/test_kubernetes.py` içinde aşağıdaki davranışlar test edilmiştir:

- pod listeleme aracının read-only komut kullanması,
- event listeleme aracının read-only komut kullanması,
- log aracının istenen tail değerini kullanması,
- geçersiz namespace ile komut çalıştırılmaması,
- geçersiz pod adı ile komut çalıştırılmaması.

Aşama 6'daki ortak araç yürütme testleri ayrıca namespace ve pod adı tür kontrollerini, tail alt/üst sınırlarını ve bool reddini doğrulamıştır.

## 7. Geliştirme ortamı bağımlılığı

Geliştirme kayıtlarında `kubectl` v1.36.1 ve Kustomize v5.8.1 kurulu olduğu görülmüştür. Ancak 22 Kasım 2026 tarihli entegrasyon ön kontrolünde `kubectl config get-contexts` boş çıktı vermiş ve `kubectl get nodes` yerel Kubernetes API'ye bağlanamamıştır. Bu nedenle gerçek cluster üstünde uçtan uca doğrulama o kontrol sırasında yapılamamıştır.

## 8. Aşama çıktısı

- Pod, event ve pod loglarını okuyabilen Kubernetes araçları.
- Salt-okunur komut yaklaşımı.
- Namespace, pod adı ve tail parametreleri için giriş doğrulaması.
- Hata ve erişim sorunlarını ele alan araç davranışı.
- Birim testleri ile güvenli komut oluşturma kontrolleri.

## 9. Sınırlar

Araçların gerçek cluster verisi döndürmesi, geçerli kubeconfig ve erişilebilir bir Kubernetes API gerektirir. Bu aşama cluster kurulumunu veya canlı cluster erişimini her ortamda garanti etmez.
