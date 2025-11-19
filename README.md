# Melbourne Günlük Minimum Sıcaklık Tahmini (LSTM)

Bu proje, derin öğrenme tekniklerinden biri olan **Uzun Kısa Süreli Bellek (LSTM - Long Short-Term Memory)** ağlarını kullanarak, Melbourne (Avustralya) şehrindeki günlük minimum sıcaklıkları tahmin etmeyi amaçlayan bir zaman serisi analizidir.

##  Proje Hakkında

Zaman serisi verileri, birbirini takip eden ve zamana bağlı desenler içeren verilerdir. Geleneksel algoritmaların aksine, LSTM ağları geçmiş verilerden öğrenerek gelecekteki değerleri tahmin etmede oldukça başarılıdır. Bu projede, geçmiş 30 günün sıcaklık verilerine bakılarak bir sonraki günün sıcaklığının tahmin edilmesi hedeflenmiştir.

##  Veri Seti

Kullanılan veri seti **"Daily minimum temperatures in Melbourne, Australia, 1981-1990"** verilerini içermektedir.

* **Kaynak:** https://www.kaggle.com/datasets/paulbrabban/daily-minimum-temperatures-in-melbourne/data
* **Kullanılan Aralık:** Veri setinin ilk 1095 günü (yaklaşık 3 yıl) kullanılmıştır.
* **Eğitim/Test Oranı:** İlk 720 gün eğitim, geri kalan 375 gün test verisi olarak ayrılmıştır.

##  Kullanılan Teknolojiler ve Kütüphaneler

Proje **Python 3** kullanılarak geliştirilmiştir. Aşağıdaki kütüphaneler kullanılmıştır:

* **TensorFlow / Keras:** LSTM modelinin oluşturulması ve eğitimi için.
* **Pandas:** Veri okuma ve manipülasyonu için.
* **NumPy:** Dizi işlemleri ve veri dönüşümleri için.
* **Scikit-learn (sklearn):** Veri normalizasyonu (MinMaxScaler) ve performans metrikleri için.
* **Matplotlib / Seaborn:** Veri görselleştirme için
