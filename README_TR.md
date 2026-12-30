# Güneş Paneli Performans İzleme ve Analiz Sistemi

[English](README.md) · [Sistem mimarisi](docs/architecture.md) · [Deneysel sonuçlar](docs/experimental-results.md)

Fiziksel güneş paneli ölçümlerini, etkileşimli bir web dashboard'unu ve denetimli regresyon deneylerini bir araya getirerek performans oranını ve verim kaybını inceleyen IoT ve makine öğrenmesi araştırma prototipi.

| Araştırma veri seti | Donanım | Örnekleme aralığı | Akademik model |
| --- | --- | --- | --- |
| 2.154 kayıt / 8 sütun | 50 W güneş paneli | 1 dakika | 4 regresyon modeli |

## Projenin amacı

Güneş panelinin üretimi, elektriksel ve çevresel koşullarla değişir. Bu çalışmada ölçülen voltaj, akım ve panel sıcaklığı ile hesaplanan güç değerlerinin performans göstergeleriyle ilişkisi incelenmiştir. Ölçümler Kahramanmaraş Sütçü İmam Üniversitesi Elektrik-Elektronik Mühendisliği laboratuvarında ESP32, INA219 ve DS18B20 kullanılarak alınmıştır.

Depodaki yerel web uygulaması Excel ölçümlerini görselleştirir ve regresyon modellerini karşılaştırır. Araştırma prototipidir; doğrudan canlı telemetri ya da doğrulanmış ileriye dönük tahmin sistemi değildir.

## Sistem mimarisi

```mermaid
flowchart LR
    A["50 W güneş paneli"] --> B["INA219: voltaj ve akım"]
    A --> C["DS18B20: sıcaklık"]
    B --> D["ESP32: ölçüm"]
    C --> D
    D --> E["Excel ölçüm kayıtları"]
    E --> F["Node.js / Express"]
    E --> G["Python / Flask"]
    F --> H["Dashboard: kayıtları yeniden oynatma"]
    G --> I["Regresyon eğitimi ve değerlendirme"]
```

Donanımla veri toplama süreci bildiride açıklanmıştır. Bu depo web ve ML yazılımını içerir; ESP32 firmware'i ve orijinal Excel veri seti depoda yoktur. [Mimari ve veri akışı (İngilizce)](docs/architecture.md).

## Akademik makine öğrenmesi deneyi

- **Problem:** Performans oranı ve verim kaybı için denetimli regresyon.
- **Veri:** 2.154 ölçüm; tarih, saat, panel voltajı, akımı, sıcaklığı, hesaplanan güç ve iki hedef.
- **Yöntem:** Bildiride %80 eğitim / %20 test ayrımı ile Decision Tree, Extra Trees, Gradient Boosting ve Support Vector Regression (SVR) karşılaştırılmıştır.
- **Hedef senaryoları:** Ölçüm Sonuçları bölümünde performans oranı için hesaplanan güç, verim kaybı için sıcaklık girdisi belirtilmiştir. Hedef bazında eksiksiz özellik listesi verilmemiştir.
- **Metrikler:** R², MAE, MSE ve RMSE.

### Bildiride raporlanan sonuçlar

| Hedef | Model | R² | MAE | MSE | RMSE |
| --- | --- | ---: | ---: | ---: | ---: |
| Performans oranı | Gradient Boosting | 0,9879 | 0,0004 | 0 | 0,0041 |
| Performans oranı | Decision Tree | 0,9875 | 0,0003 | 0 | 0,0042 |
| Verim kaybı | Extra Trees | 1 (raporlanan) | 0,0038 | 0,0006 | 0,0249 |
| Verim kaybı | Decision Tree | 1 (raporlanan) | 0,0069 | 0,0009 | 0,0301 |

Kaynak: Bildiri, Tablo 2 ve 3. Bunlar **bildirideki deneysel değerlerdir**, bu güncellemede yeniden eğitim yapılarak üretilmemiştir. Performans oranında Gradient Boosting R² ve RMSE, Decision Tree ise MAE açısından öndedir. Verim kaybında iki ağaç modelinin yuvarlanmış R² değeri 1'dir ancak Extra Trees üç hata metriğinde daha iyidir. Bildirinin sonuç metninde Decision Tree, özetinde her iki model belirtilmiştir.

R²'nin 1 veya MSE'nin 0 olarak raporlanması hatasız tahmini kanıtlamaz. [Tam sonuç tabloları ve teknik değerlendirme (İngilizce)](docs/experimental-results.md).

## Mevcut uygulama

| Bileşen | İşlev |
| --- | --- |
| İzleme paneli | Excel kayıtlarını 2 saniyede bir oynatma; voltaj, akım, güç, sıcaklık, performans oranı ve verim kaybını görselleştirme |
| ML ekranı | Hedef, özellik, algoritma ve test oranı seçimi; metrik tablosu ve R² grafiği |
| Flask servisi | Sayısal veri hazırlama, yapılandırılabilir holdout ayrımı, eğitimde fit edilen ölçekleyici, regresyon eğitimi ve test |
| Toplu deney | `panel.py` ile mevcut hedefler üzerinde 10 modeli karşılaştırma ve Excel sonuç tablosu üretme |

Akademik deneyde **dört model** kullanılmıştır. Mevcut uygulama Linear Regression, Ridge, Lasso, Random Forest, XGBoost ve LightGBM'yi de destekler (son ikisi Flask servisinde kurulumlarına bağlıdır). Ek algoritmalar için doğrulanmış akademik skor bulunmamaktadır.

## Teknolojiler

- **Donanım:** ESP32, INA219, DS18B20.
- **ML/veri:** Python, pandas, NumPy, scikit-learn, XGBoost, LightGBM, OpenPyXL.
- **API:** Node.js, Express, Multer, SheetJS (xlsx), Flask, Flask-CORS.
- **Arayüz:** HTML, CSS, JavaScript, Bootstrap, Chart.js.

## Yerel kurulum

Node.js/npm ve Python 3 gereklidir. Proje kökünde iki terminal açın:

**Terminal 1 — dashboard**
```bash
npm ci
node server.js
```

**Terminal 2 — ML servisi (Windows PowerShell)**
```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe ml_module/ml_server.py
```

Linux/macOS için Python yolu `.venv/bin/python` olarak kullanılabilir.

http://localhost:3000 adresini açın, uygun sütunları içeren Excel dosyanızı yükleyin ve Makine Öğrenmesi ekranında hedef, girdiler, modeller ve test oranını seçin. Paylaşılan veri görünmüyorsa dosyayı yeniden yükleyin. Flask API 5000 numaralı portta çalışır. Orijinal ölçüm verisi depoda dağıtılmamaktadır. [Veri şeması ve API ayrıntıları](docs/architecture.md). Yalnızca güvenilen yerel dosyaları kullanın; prototip genel erişime açılmak için güvenlik açısından hazır değildir.

## Depo yapısı

| Yol | İşlev |
| --- | --- |
| [index.html](index.html), [app.js](app.js), [style.css](style.css) | Dashboard |
| [server.js](server.js) | Excel yükleme ve dashboard API |
| [ml_module/](ml_module/) | Makine öğrenmesi arayüzü, Flask API ve yerel test betikleri |
| [panel.py](panel.py) | Toplu regresyon deneyi |
| [requirements.txt](requirements.txt), [package.json](package.json) | Bağımlılıklar |
| [docs/architecture.md](docs/architecture.md) | Mimari ve veri akışı |
| [docs/experimental-results.md](docs/experimental-results.md) | Deneysel sonuçlar ve sınırlılıklar |

## Metodolojik sınırlılıklar

Mevcut kodda rastgele eğitim/test ayrımı kullanılır; kronolojik doğrulama yoktur. Yakın zamanlı ölçümler iki kümeye dağılabilir. Hedeflerin girdilerden hesaplanabilmesi nedeniyle formül tabanlı karşılaştırma ve veri sızıntısı kontrolü gerekir. Orijinal ölçüm dosyası, hedef formülleri, akademik ayrım indeksleri ve tam model ayarları depoda bulunmadığı için sonuçlar birebir yeniden üretilemez. Bildirideki örnek güç birimleri ve değerleri de doğrulama gerektirir. Genel saha başarısı, ileriye dönük tahmin, arıza teşhisi ya da nedensel sıcaklık etkisi kanıtlanmış değildir.

## Akademik çalışma ve yazarlar

**Güneş Paneli Performans İzleme ve Analiz Sistemi** (Solar Panel Performance Monitoring and Analysis System)

Ebubekir Samet Gözübenli, Sevim Aleyna Tok, Göksel Karaçalı, Mustafa Mert Ertit, Doç. Dr. Yavuz Canbay, Doç. Dr. Furkan Dinçer.

Kahramanmaraş Sütçü İmam Üniversitesi Mühendislik ve Mimarlık Fakültesi — Bilgisayar Mühendisliği ve Elektrik-Elektronik Mühendisliği.

Araştırma düzeni ve deneysel değerler gönderilen bildiriden alınmıştır. Kongre/yayın adı, DOI ve yayın bağlantısı doğrulanmadığından eklenmemiştir.
