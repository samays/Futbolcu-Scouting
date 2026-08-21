# ⚽ Futbolcu Değer Artışı Tahmini

Bu proje, **Veri Bilimi ve Yapay Zeka Yaz Okulu** kapsamında Kaggle'daki bir veri bilimi yarışması için geliştirilmiştir.

Projenin amacı, futbolcuların mevcut istatistikleri ve özelliklerinden yararlanarak **piyasa değerlerinin belirli kriterlere göre artıp artmayacağını** makine öğrenmesi modelleri ile tahmin etmektir.

---

## 📊 Proje Amacı

Verilen futbolcu istatistikleri ve özelliklerine dayanarak, bir futbolcunun piyasa değerinde artış yaşayıp yaşamayacağını (`value_increased`) tahmin eden bir sınıflandırma modeli geliştirilmiştir.

### 🎯 "Değeri Artan Oyuncu" Tanımı

Bir futbolcunun `value_increased = True` olarak kabul edilmesi için aşağıdaki koşulların sağlanması gerekmektedir:

- **22/23 sezon başında (Eylül 2022)** piyasa değeri **5 milyon doların altında** olmalıdır.
- **24/25 sezon başında (Eylül 2024)** piyasa değeri **10 milyon dolar veya üzerinde** olmalıdır.
- Oyuncunun doğum tarihi **01.01.2000 veya sonrası** olmalıdır.

Yarışmanın amacı, `sample_submission.csv` formatına uygun şekilde test verilerindeki oyuncular için `value_increased` değerini `True` veya `False` olarak tahmin etmektir.

---

## 🚀 Kullanılan Teknolojiler

- **Python**
- **Pandas** – Veri manipülasyonu ve analiz
- **NumPy** – Sayısal işlemler
- **Scikit-learn** – Makine öğrenmesi
- **Matplotlib** – Veri görselleştirme
- **Seaborn** – Veri görselleştirme

---

## 📋 Veri Seti

Projede üç temel dosya kullanılmaktadır:

```text
train.csv
test.csv
sample_submission.csv
```

Veri setleri farklı kaynaklardan elde edilen futbolcu bilgilerini içermektedir.

Başlıca veri kaynakları:

- **Transfermarkt** – Futbolcu piyasa değerleri
- **Football Manager (FM)** – Oyuncu yetenekleri ve futbolcu özellikleri

Veri setinde oyuncuların fiziksel, teknik ve mental özelliklerinin yanı sıra pozisyon, ayak tercihi, milli takım istatistikleri ve piyasa değerleri gibi bilgiler bulunmaktadır.

---

## 🔎 Veri Ön İşleme

Modelleme öncesinde ham veri üzerinde çeşitli temizleme ve dönüştürme işlemleri uygulanmıştır.

### Fiziksel Özelliklerin Temizlenmesi

`Height` ve `Weight` sütunlarında bulunan birimler temizlenerek değerler sayısal formata dönüştürülmüştür.

Örneğin:

```text
"185CM" → 185
"78KG"  → 78
```

### Pozisyon Bilgisi

`Positions` sütunundan oyuncunun birincil pozisyonunu temsil eden:

```text
Primary_Position
```

özelliği oluşturulmuştur.

### Milli Takım İstatistikleri

`Caps / Goals` sütunundaki bilgiler ayrıştırılarak:

- `Caps`
- `Goals`

olmak üzere iki ayrı özellik oluşturulmuştur.

---

## 🛠️ Özellik Mühendisliği

Modelin futbolcular arasındaki farklılıkları daha iyi öğrenebilmesi amacıyla yeni özellikler oluşturulmuştur.

### Pozisyon Özellikleri

Oyuncuların pozisyonlarına göre aşağıdaki binary özellikler oluşturulmuştur:

```text
is_gk
is_def
is_mid
is_att
```

Bu değişkenler oyuncunun:

- Kaleci
- Defans
- Orta saha
- Hücum

pozisyonlarından hangisine ait olduğunu temsil etmektedir.

### Oyuncu Yetenek Skorları

Football Manager özelliklerinden yararlanılarak üç temel özet skor oluşturulmuştur:

```text
phy  → Fiziksel yetenekler
tech → Teknik yetenekler
ment → Mental yetenekler
```

### Gelişim Potansiyeli

Oyuncunun `Potential` ve `Ability` değerleri arasındaki fark hesaplanarak:

```text
dev = Potential - Ability
```

özelliği oluşturulmuştur.

Bu değişken oyuncunun mevcut seviyesine kıyasla gelişim potansiyelini temsil etmektedir.

### Ayak Tercihi

Oyuncunun sağ ayaklı olup olmadığını gösteren:

```text
right
```

binary değişkeni oluşturulmuştur.

---

## 🧹 Özellik Seçimi

Eksik veri oranı **%50'nin altında** olan sayısal özellikler değerlendirmeye alınmıştır.

Çok yüksek oranda eksik veri içeren özellikler modelleme sürecinden çıkarılmıştır.

Bu yaklaşım sayesinde modelin gereksiz veya güvenilirliği düşük değişkenlerden etkilenmesi azaltılmıştır.

---

## 🔧 Eksik Veri Yönetimi ve Ölçekleme

Sayısal değişkenlerdeki eksik değerler:

```python
SimpleImputer(strategy="median")
```

kullanılarak medyan değerlerle doldurulmuştur.

Logistic Regression gibi ölçeklemeye duyarlı modeller için:

```python
StandardScaler()
```

kullanılmıştır.

Ağaç tabanlı modeller olan Random Forest ve Gradient Boosting için ölçekleme gerekli olmadığından model yapısına göre uygun preprocessing uygulanmıştır.

---

## 🤖 Kullanılan Makine Öğrenmesi Modelleri

Projede üç farklı sınıflandırma algoritması karşılaştırılmıştır:

### 1. Logistic Regression

Doğrusal bir sınıflandırma modeli olarak temel karşılaştırma modeli şeklinde kullanılmıştır.

### 2. Random Forest

Birden fazla karar ağacının birlikte kullanılmasıyla güçlü ve doğrusal olmayan ilişkileri öğrenebilen ensemble modelidir.

### 3. Gradient Boosting

Zayıf öğrenicilerin ardışık şekilde birleştirilmesiyle daha güçlü bir sınıflandırıcı oluşturan boosting algoritmasıdır.

---

## ⚖️ Sınıf Dengesizliği

`value_increased` hedef değişkeninde sınıflar dengeli değildir.

Bu nedenle model eğitiminde sınıf ağırlıklarından yararlanılmıştır:

```python
class_weight="balanced"
```

Bu yaklaşım, azınlık sınıfındaki oyuncuların model tarafından göz ardı edilmesini azaltmayı amaçlamaktadır.

---

## 📈 Model Değerlendirme

Veri setinin %80'i eğitim, %20'si validasyon amacıyla kullanılmıştır.

```python
train_test_split(
    test_size=0.20,
    random_state=42,
    stratify=y
)
```

Modeller iki temel metrik üzerinden karşılaştırılmıştır:

### F1 Score

Özellikle sınıf dengesizliği bulunan problemlerde Precision ve Recall arasındaki dengeyi değerlendirmek için kullanılmıştır.

### ROC-AUC

Modelin pozitif ve negatif sınıfları birbirinden ayırma başarısını ölçmek için kullanılmıştır.

---

## 📊 Model Sonuçları

Validasyon setinde elde edilen sonuçlar:

| Model | F1 Score | ROC-AUC |
|---|---:|---:|
| Logistic Regression | 0.2979 | 0.6483 |
| Random Forest | 1.0000 | 1.0000 |
| Gradient Boosting | 1.0000 | 1.0000 |

### 🏆 En İyi Model

Validasyon sonuçlarına göre:

**Random Forest** ve **Gradient Boosting** modelleri en yüksek performansı göstermiştir.

Her iki model de:

```text
F1 Score  : 1.0000
ROC-AUC   : 1.0000
```

sonucuna ulaşmıştır.

> **Not:** Validasyon performansının 1.00 olması nedeniyle modelde olası overfitting ve data leakage ihtimalleri ayrıca kontrol edilmelidir. Özellikle hedef değişkenin oluşturulmasında kullanılan gelecekteki piyasa değerlerinin model özellikleri arasında doğrudan veya dolaylı olarak bulunmadığından emin olunmalıdır.

---

## 🎯 Threshold Optimization

Sınıflandırma modellerinde varsayılan karar eşiği olan `0.50` doğrudan kullanılmak yerine farklı threshold değerleri test edilmiştir.

Amaç:

> **F1 Score'u maksimum yapan optimal threshold değerini bulmak**

ve bu threshold'u test setindeki tahminlerde kullanmaktır.

Bu yaklaşım özellikle sınıf dengesizliği bulunan problemlerde modelin pozitif sınıfı yakalama performansını iyileştirmeye yardımcı olabilir.

---

## 🧪 Test Tahminleri

En başarılı model kullanılarak test setindeki oyuncular için `value_increased` tahminleri oluşturulmuştur.

Test setinde toplam:

```text
310 oyuncu
```

bulunmaktadır.

Model sonucunda:

```text
True  → 3 oyuncu
False → 307 oyuncu
```

tahmin edilmiştir.

Sonuçlar Kaggle yarışmasının beklediği formatta:

```text
submission.csv
```

dosyasına aktarılmıştır.

---

## 📁 Proje Yapısı

```text
futbolcu-deger-artisi/
│
├── train.csv
├── test.csv
├── sample_submission.csv
├── submission.csv
├── notebook.ipynb
└── README.md
```

---

## 💻 Projeyi Çalıştırma

### 1. Projeyi Klonlayın

Projeyi bilgisayarınıza veya Google Colab ortamına aktarın.

### 2. Gerekli Kütüphaneleri Kurun

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

### 3. Veri Dosyalarını Ekleyin

Aşağıdaki dosyaların proje dizininde bulunduğundan emin olun:

```text
train.csv
test.csv
sample_submission.csv
```

### 4. Notebook'u Çalıştırın

Notebook içerisindeki hücreleri sırasıyla çalıştırarak:

1. Verileri yükleyin.
2. Veri yapısını inceleyin.
3. Veri temizleme işlemlerini gerçekleştirin.
4. Feature engineering uygulayın.
5. Modelleri eğitin.
6. Modelleri karşılaştırın.
7. Optimal threshold değerini belirleyin.
8. Test tahminlerini oluşturun.
9. `submission.csv` dosyasını oluşturun.

---

## 🔮 Gelecekte Yapılabilecek İyileştirmeler

Projenin daha ileri seviyeye taşınması için aşağıdaki çalışmalar yapılabilir:

- Hyperparameter tuning uygulanması
- `GridSearchCV` ve `RandomizedSearchCV` kullanılması
- Stratified K-Fold Cross Validation uygulanması
- Feature importance analizi
- SHAP ile model açıklanabilirliğinin incelenmesi
- Data leakage kontrollerinin daha kapsamlı yapılması
- Farklı ensemble modellerinin denenmesi
- XGBoost / LightGBM / CatBoost modellerinin karşılaştırılması
- Precision-Recall AUC metriğinin eklenmesi
- Model calibration analizi
- Kaggle leaderboard sonuçlarının validasyon sonuçlarıyla karşılaştırılması

---

## 📌 Proje Özeti

Bu projede futbolcuların piyasa değerlerinde gelecekte gerçekleşebilecek önemli artışların tahmin edilmesi amacıyla uçtan uca bir makine öğrenmesi süreci uygulanmıştır.

Proje kapsamında:

**Veri Ön İşleme → Feature Engineering → Modelleme → Model Karşılaştırma → Threshold Optimization → Test Tahmini → Kaggle Submission**

adımları gerçekleştirilmiştir.

Bu çalışma, futbolcu performans verilerinin ve piyasa değerlerinin makine öğrenmesi yöntemleriyle analiz edilerek **gelecekte yüksek değer artışı potansiyeline sahip oyuncuların belirlenmesi** üzerine kurulmuştur.

---

## 📧 İletişim

Proje hakkında soru, öneri veya geri bildirimler için iletişime geçebilirsiniz.