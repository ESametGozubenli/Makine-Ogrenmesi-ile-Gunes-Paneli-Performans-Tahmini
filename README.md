# Solar Panel Performance Monitoring & Machine Learning
### ESP32-based measurement · Interactive dashboard · Regression model comparison

**Türkçe proje özeti** — Bu çalışmada güneş panelinin elektriksel ve sıcaklık verileri ölçülerek performans analizi için bir veri kümesi oluşturuldu. Ölçümler web arayüzünde görselleştiriliyor; ayrı bir Python makine öğrenmesi servisi ile farklı regresyon algoritmaları karşılaştırılabiliyor.

> **Önemli ayrım:** Dashboard, yüklenen Excel ölçümlerini **2 saniyelik aralıklarla yeniden oynatır**; bu, web uygulamasının doğrudan ESP32'den gerçek zamanlı veri okuduğu anlamına gelmez. Eğitim sonuçları, mevcut veri seti ve seçilen değişkenlere bağlıdır.

## 🎯 Problem ve yaklaşım

Güneş panellerinin güç üretimi, sıcaklığı ve performans göstergelerini birlikte incelemek; farklı makine öğrenmesi algoritmalarının bu değişkenleri ne kadar iyi modelleyebildiğini karşılaştırmak amaçlandı.

- **Donanım / veri toplama:** ESP32, INA219 (elektriksel ölçümler) ve DS18B20 (sıcaklık). Çalışma kapsamında yaklaşık **1 dakikalık aralıklarla 2.154 kayıt** toplandı.
- **Görselleştirme:** Voltaj (V), akım (mA), güç (mW), panel sıcaklığı (°C), performans oranı ve verim kaybını gösteren dashboard.
- **Makine öğrenmesi:** Kullanıcının seçtiği hedef ve girdilerle regresyon modellerinin eğitilmesi ve R², MAE, MSE, RMSE üzerinden karşılaştırılması.
- **Çalışma biçimi:** Node.js/Express dashboard servisi ve Python/Flask ML servisi yerel ortamda birlikte çalışır.

## 🧩 Sistem mimarisi

```text
ESP32 + INA219 + DS18B20
        │
        ▼
  Toplanan ölçümler
        │
        ▼
   Excel veri dosyası
        │
        ├──► Node.js / Express :3000 ──► Dashboard
        │                                  (Excel kayıtlarını 2 sn'de bir gösterir)
        │
        └──► Python / Flask :5000 ────► ML arayüzü
                                            │
                                            ▼
                                    Model eğitimi / test
                                            │
                                            ▼
                                     R² · MAE · MSE · RMSE
```

Bu depoda **web dashboard, Excel yükleme ve ML model karşılaştırma kodları** bulunmaktadır. ESP32 firmware dosyaları ve özgün ölçüm Excel'i mevcut depo ağacında yer almıyor; bunların bu depodan doğrudan çalıştırılabildiği iddia edilmemektedir.

## 🛠️ Teknolojiler

| Katman | Kullanılan teknolojiler |
| --- | --- |
| Sensör ve kontrol | ESP32, INA219, DS18B20 |
| Kullanıcı arayüzü | HTML, CSS, JavaScript, Bootstrap, Chart.js |
| Dashboard API | Node.js, Express, Multer, xlsx |
| ML API | Python, Flask, pandas, NumPy, scikit-learn |
| Regresyon modelleri | Linear, Ridge, Lasso, Decision Tree, Random Forest, Gradient Boosting, Extra Trees, SVR, XGBoost, LightGBM |

*XGBoost ve LightGBM, ML API'de kurulu olmalarına bağlı olarak listelenir.*

## 📁 Depo yapısı

```text
.
├── index.html                 # Dashboard sayfası
├── app.js                     # Kayıtları yeniden oynatma, grafik ve tablo mantığı
├── style.css                  # Arayüz stilleri
├── server.js                  # Excel yükleme ve dashboard API (3000)
├── ml_module/
│   ├── ml.html                # ML arayüzü
│   ├── ml.js                  # ML isteği ve sonuç grafiklerinin çizimi
│   ├── ml_server.py           # Flask ML API (5000)
│   ├── test_ml.py             # Yerel API deneme betiği (veri dosyası gerektirir)
│   └── test_fix.py            # Yerel test / hata giderme betiği
├── panel.py                   # Excel üzerinden toplu model karşılaştırması
├── requirements.txt           # Python bağımlılıkları
├── package.json               # Node bağımlılıkları
├── package-lock.json
└── README.md
```

## 🚀 Yerel ortamda çalıştırma

**Gereksinimler:** Node.js/npm, Python 3 ve uygun sütunları içeren bir `.xlsx` veya `.xls` ölçüm dosyası. Orijinal ölçüm dosyası depoda yoktur.

**1. Dashboard servisi** (proje kökünde):

```bash
npm ci
node server.js
```

Dashboard: **http://localhost:3000**

**2. ML servisi** (ayrı terminalde, yine proje kökünden):

```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python ml_module/ml_server.py
```

ML servisi: **http://localhost:5000**; ML arayüzüne dashboard üzerindeki **Makine Öğrenmesi** bağlantısından gidilebilir.

**3. Kullanım:** Önce dashboard'da Excel dosyanızı yükleyin. Kaydedilmiş satırlar grafiklerde 2 saniyelik aralıklarla görüntülenir. ML ekranında hedef değişkeni (Y), giriş özelliklerini (X), algoritmaları ve test oranını seçerek sonuçları karşılaştırabilirsiniz.

**Beklenen alan örnekleri:** `PANEL VOLTAJI (V)`, `PANEL AKIMI (mA)`, `ÜRETİLEN GÜÇ (mW)`, `PANEL SICAKLIĞI (°C)`, `PERFORMANS ORANI`, `VERİM KAYBI`. Dashboard tarafındaki ayrıştırıcı `VOLTAJ`, `AKIM`, `GÜÇ`, `SICAKLIĞI`, `ORANI` ve `KAYBI` parçalarını arar. Gerçek sütun adlarının ve birimlerin dosya ile uyumlu olması gerekir.

## 🤖 Makine öğrenmesi yaklaşımı

- **Problem:** Sayısal hedefler için denetimli regresyon.
- **Ön işleme:** Excel okunur; tarih/saat alanları uygun olduğunda dönüştürülür; uygun olmayan metin alanları ve eksik değerli satırlar çıkarılır. ML servisi sabit sütunları da eler.
- **Veri ayrımı:** `train_test_split` ile rastgele eğitim/test bölünmesi (varsayılan **%80/%20**, `random_state=42`).
- **Ölçekleme:** `StandardScaler` yalnızca eğitim verisinde fit edilir; test verisine transform uygulanır.
- **Karşılaştırma:** R² (yüksek daha iyi), MAE/MSE/RMSE (düşük daha iyi).

### Çalışmada değerlendirilen örnek hedefler

| Hedef | Değerlendirilen / öne çıkan model |
| --- | --- |
| Performans oranı | Gradient Boosting |
| Verim kaybı | Decision Tree ve Extra Trees |

Bu model seçimleri proje çalışmasının özetidir; **sayısal test skorları bu depoda doğrulanabilir sonuç dosyası olarak yer almıyor**. Dolayısıyla burada doğrulanmamış performans yüzdeleri verilmemiştir.

### Metodolojik sınırlar

Bu depo bir **ders / prototip çalışmasını** temsil eder. Kodda rastgele eğitim-test ayrımı kullanılır: aynı zaman serisindeki yakın ölçümler iki kümeye dağılabilir. Gerçek gelecek tahmini veya saha dağıtımı için **kronolojik ayrım, zamansal çapraz doğrulama ve veri sızıntısı kontrolü** gerekir. Ayrıca güç (V × I), performans oranı ve verim kaybı gibi türetilmiş değişkenler arasında matematiksel ilişki varsa, özellik seçimi dikkatle yapılmalıdır. Mevcut sonuçlar otomatik arıza teşhisi kanıtı değildir.

## 🔌 API uç noktaları

| Servis | Yöntem / uç nokta | İşlev |
| --- | --- | --- |
| Express | `POST /api/upload` | Excel dosyasını yükleme |
| Express | `GET /api/veriler` | Dashboard kayıtları |
| Express | `GET /api/kolonlar` | Yüklenen sütun adları |
| Flask | `POST /ml/upload` | ML için Excel yükleme |
| Flask | `GET /ml/columns` | ML veri sütunları |
| Flask | `GET /ml/algorithms` | Kullanılabilir modeller |
| Flask | `POST /ml/train` | Model eğitimi / değerlendirme |

## 📊 Görseller ve tekrarlanabilirlik

Bu depo sürümünde doğrulanmış arayüz ekran görüntüleri ve anonimleştirilmiş örnek veri dosyası bulunmuyor. Uygulama çalıştırıldıktan sonra gerçek dashboard ve model karşılaştırması ekran görüntüleri `docs/images/` altına eklenebilir; README'ye yalnızca **gerçek** çıktılar ve bunların deney koşulları konmalıdır. Özgün kayıtların paylaşımı veri sahipliği ve gizlilik açısından değerlendirilmelidir.

`panel.py`, toplu deney için `sadeleşmiş_veri_DÜZELTİLMİŞ.xlsx` adlı **yerel** dosyayı bekler ve `tum_hedefler_model_karsilastirmasi.xlsx` üretir. Bu veri dosyası depoda bulunmadığından betik mevcut depoyla tek başına yeniden üretilebilir değildir. Web ML arayüzü ise kullanıcı tarafından yüklenen dosya ile çalışır.

## 👤 Proje ve portföy

Bilgisayar mühendisliği kapsamında geliştirilen bu çalışma; **IoT veri toplama, veri işleme, model karşılaştırma ve web tabanlı görselleştirmeyi** aynı iş akışında birleştirir.

**Geliştirici / proje koordinasyonu:** Ebubekir Samet Gözübenli.

---

*Project summary (EN):* An ESP32 sensor-based solar-panel monitoring prototype with an Excel-driven web dashboard and a Flask regression-comparison service. The dashboard replays recorded measurements; it does not stream directly from an ESP32. Machine-learning results are exploratory and should not be interpreted as validated future forecasting or fault detection.
