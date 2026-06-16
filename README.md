# 2025/2026 Trendyol Süper Lig — Takım Oyun Stillerinin Makine Öğrenmesi ile Analizi

2025/2026 Trendyol Süper Lig sezonunda yer alan **18 takımın** sezonluk istatistikleri kullanılarak,
takımların oyun stillerine göre **kümelenmesi** ve istatistiklerden **lig sıralamasının tahmin
edilmesi** üzerine bir çalışmadır.
> Hazırlayan: **Burak Ali Bodur**

---

## İçindekiler
- [Problem](#problem)
- [Veri Seti](#veri-seti)
- [Yöntem](#yöntem)
- [Öne Çıkan Bulgular](#öne-çıkan-bulgular)
- [Kurulum ve Çalıştırma](#kurulum-ve-çalıştırma)
- [Proje Yapısı](#proje-yapısı)
- [Sınırlılıklar](#sınırlılıklar)
- [Kaynaklar](#kaynaklar)

---

## Problem
Futbolda her takım farklı bir oyun tarzı benimser; kimi takımlar topa sahip olmayı, kimileri hızlı
geçiş ve kontratağı tercih eder. Bu çalışma iki soruya yanıt arar:

1. Süper Lig takımları istatistiklerine bakılarak oyun stiline göre gruplanabilir mi?
2. İstatistiklerden lig sıralamasını tahmin etmek mümkün mü?

Veri seti sezonun **tamamını** (18 takım) kapsadığı için bir örneklem değil, **popülasyon** verisidir;
dolayısıyla örnekleme hatası yoktur.

## Veri Seti
- **Kaynak:** [SofaScore](https://www.sofascore.com) platformundan **manuel** olarak derlenmiştir.
- **Boyut:** 18 gözlem (takım) × 60+ istatistiksel değişken.
- **Kategoriler:** hücum, şut, pas & top kontrolü, savunma.
- **Hedef değişken (regresyon):** `lig_sirasi` (1 = şampiyon, 18 = son sıra).
- Veri eğitim/öğrenim amaçlı kişisel olarak toplanmıştır.

Dosya: [`data/superlig_2025_26_final.csv`](data/superlig_2025_26_final.csv)

## Yöntem
Analiz iki aşamadan oluşur:

**1. Kümeleme (gözetimsiz)**
- Ön işleme: `StandardScaler` ile standartlaştırma, görselleştirme için `PCA`.
- `K-Means` (optimal k, Elbow + Silhouette ile incelenmiş; `k=4` seçilmiştir).
- `Ward` bağlantılı **Hiyerarşik Kümeleme** (dendrogram ile).

**2. Regresyon (gözetimli) — lig sırası tahmini**
- `Lasso`, `ElasticNet`, `XGBoost Regressor`.
- Metrikler: R², MSE, MAE, RMSE.

**3. Yorumlanabilirlik**
- XGBoost için `SHAP`.
- Lasso/ElasticNet için katsayı tabanlı önem.
- Üç modelin ortak değişkenleri **Venn diyagramı** ile kesişim analizi.

## Öne Çıkan Bulgular
- Takımlar dört oyun stiline ayrıldı: **Elit Dominantlar**, **Standart Performanslı**,
  **Düşük Performanslı**, **Savunmacı Uzman**. K-Means ve hiyerarşik kümeleme sonuçları
  birbiriyle yüksek uyum gösterdi.
- **Göztepe**, düşük top kontrolüne rağmen en az gol yiyen takım olarak istatistiksel açıdan
  tek başına bir küme oluşturdu — çalışmanın en dikkat çekici bulgusu.
- Regresyonda **Lasso** en dengeli modeldi (Test R² ≈ 0.775).
- Üç modelin **ortak (kesişim) değişkenleri**: *ceza sahası içi gol*, *maç başına yenilen gol*,
  *penaltıdan atılan gol* — lig sıralamasını belirleyen en tutarlı göstergeler.

| Model | Test R² |
|-------|-----------------|
| Lasso Regression | 0.775 |
| ElasticNet | 0.668 |
| XGBoost Regressor | 0.571 |

Üretilen grafikler (korelasyon matrisi, PCA, Elbow/Silhouette, K-Means & hiyerarşik scatter,
dendrogram, SHAP, Venn) notebook içinde görüntülenir; istenirse [`figures/`](figures/) klasörüne
de kaydedilebilir.

## Kurulum ve Çalıştırma
```bash
# 1) depoyu klonla
git clone https://github.com/<kullanici-adi>/superlig-2025-26-analysis.git
cd superlig-2025-26-analysis

# 2) (önerilir) sanal ortam
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3) bağımlılıklar
pip install -r requirements.txt

# 4) notebook'u aç ve çalıştır
jupyter notebook src/analiz.ipynb
```
Notebook hücreleri sırayla çalıştırıldığında tüm grafikler ve tablolar doğrudan
notebook içinde görüntülenir. (Veri yolu notebook içinde `../data/superlig_2025_26_final.csv`
olarak ayarlıdır; notebook'u `src/` klasöründen çalıştırın.)

## Proje Yapısı
```
superlig-2025-26-analysis/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── superlig_2025_26_final.csv
├── src/
│   └── analiz.ipynb
└── figures/            # üretilen grafikler (isteğe bağlı)
```

## Sınırlılıklar
- **Küçük veri seti:** 18 gözlem, tek sezon. `train_test_split` ile test seti ~5 takımdan oluşur;
  bu nedenle regresyon test metrikleri yüksek varyanslıdır ve dikkatle yorumlanmalıdır.
- **Ölçekleme/PCA tüm veri üzerinde** fit edilmiştir; bu küçük ölçekte ihmal edilebilir düzeyde
  bir veri sızıntısı oluşturur. Daha sıkı bir kurulum için ölçekleme yalnızca eğitim setine fit
  edilebilir.
- `k=4` küme sayısı, Silhouette skoru `k=3`'ü işaret etse de Göztepe'nin eşsiz profili nedeniyle
  tercih edilmiştir (yorumlanabilirlik gerekçesiyle).

## Kaynaklar
- Diquigiovanni & Scarpa (2019), *Analysis of association football playing styles* — https://arxiv.org/pdf/1805.10933
- Moustakidis et al. (2023), *Football performance metrics with AI* — https://www.mdpi.com/1999-5903/15/5/174
- *Machine learning application in soccer: a systematic review* (2022) — https://pmc.ncbi.nlm.nih.gov/articles/PMC9806754/
- *Mapping football tactical behavior with AI: a systematic review* (2025) — https://www.frontiersin.org/journals/sports-and-active-living/articles/10.3389/fspor.2025.1569155/full

---
*Bu çalışma eğitim amaçlıdır. Veriler SofaScore'dan kişisel olarak derlenmiştir.*
