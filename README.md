# PlayMiner
FET445 Data Mining Course Project – Clustering and Classification Analysis on Google Play Store Apps (Team PlayMiner)
# PlayMiner – Google Play Store Uygulama Analizi
**Sunum Videosu (YouTube):** [Videoyu İzle](https://youtu.be/I1KbmU4hmYU?si=PEFIUasq1g46JaH2)

Bu proje, **Veri Madenciliği (FET445)** dersi kapsamında Google Play Store'daki mobil uygulamaların hangi özelliklerle yüksek kullanıcı memnuniyetine (`Rating >= 4.5`) ulaştığını ve hangi doğal pazar segmentlerine ayrıldığını incelemektedir.

## Ekip
* **Sümeyye Kılıçdere** (23040101055) – Öznitelik mühendisliği, Karar Ağacı, Random Forest, LightGBM ve performans değerlendirmesi
* **Sedra Alhashmi** (23040101076) – Veri temizleme, tablo birleştirme, EDA, K-Means kümeleme ve Lojistik Regresyon

## Veri Seti
* **Kaynak:** [Google Play Store Apps (Kaggle)](https://www.kaggle.com/datasets/lava18/google-play-store-apps)
* `data/googleplaystore.csv`: Uygulama bilgileri (10.841 satır, 13 sütun)
* `data/googleplaystore_user_reviews.csv`: Kullanıcı yorumları ve duygu skorları (64.295 satır, 5 sütun)

## Klasör Yapısı
* `data/` – Ham ve temizlenmiş veri setleri
* `notebooks/` – Keşifsel veri analizi (EDA) ve modelleme Jupyter defterleri
* `src/` – Veri temizleme ve yardımcı Python betikleri
