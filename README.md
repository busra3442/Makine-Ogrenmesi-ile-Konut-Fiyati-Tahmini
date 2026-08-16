# 🏡 RentWise: Makine Öğrenmesi ile Konut Fiyat Tahmini

Bu proje; ham konut ilan verilerini işlenebilir hale getirerek, regresyon modelleri (Doğrusal Regresyon ve 2. Derece Polinomal Regresyon) ile konut satış/kira fiyatlarını tahmin eden uçtan uca bir makine öğrenmesi boru hattıdır.

---

## 📌 Proje Adımları

1. **Keşifçi Veri Analizi (EDA):**
   - Eksik ve yinelenen verilerin analizi ve temizlenmesi.
   - **IQR (Interquartile Range)** yöntemi ile fiyat ve metrekaredeki aykırı değerlerin filtrelenmesi.
   - Sayısal değişkenler arası korelasyon analizleri ve dağılım grafikleri.

2. **Öznitelik Mühendisliği (Feature Engineering):**
   - Bina yaşı aralıklarının ve bulunduğu kat sözel ifadelerinin sayısal forma dönüştürülmesi.
   - Kategorik niteliklerin (*Şehir, Isıtma Tipi, Eşya Durumu vb.*) kukla değişken tuzağı (*dummy variable trap*) engellenerek **One-Hot Encoding** ile kodlanması.

3. **Modelleme ve Ön İşleme:**
   - Veri sızıntısını (*data leakage*) önlemek adına verinin `%80 Eğitim - %20 Test` olarak bölünmesi.
   - Sayısal özniteliklerin `StandardScaler` ile ölçeklendirilmesi.
   - **Doğrusal Regresyon (Linear Regression)** taban modelinin kurulması.
   - **2. Derece Polinomal Regresyon (Polynomial Regression - Degree 2)** ile doğrusal olmayan ilişkilerin modellenmesi.

4. **Değerlendirme Metrikleri:**
   - Modeller $R^2$ (Belirleme Katsayısı), MAE (Ortalama Mutlak Hata) ve RMSE (Kök Ortalama Kare Hata) metrikleri üzerinden kıyaslanmıştır.

---

## 🛠️ Kullanılan Teknolojiler ve Kütüphaneler

- **Dil:** Python
- **Veri Analizi & Ön İşleme:** Pandas, NumPy
- **Görselleştirme:** Matplotlib, Seaborn
- **Makine Öğrenmesi:** Scikit-Learn

---
## 📈 Kullanılan Veri Seti
https://www.kaggle.com/datasets/cabbar14ylnce/trkiye-home-price-data

## ⌨️ Projemi Anlattığım Medium Yazım
https://medium.com/@busrasevindik182/makine-%C3%B6%C4%9Frenmesi-ile-konut-fiyat-tahmini-u%C3%A7tan-uca-veri-bilimi-projesi-4797cd7fbed1?sharedUserId=busrasevindik182
