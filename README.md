# Dioriel – Elmas Fiyat Tahmini ve Analizi

**Ders:** Veri Madenciliği (FET445), Güz 2026 – Dr. Yıldız Karadayı
**Rota:** Regresyon
**Ekip:** Dioriel
**Depo:** https://github.com/Asia2327/dioriel-fet445

| Üye | Öğrenci no | Not defteri | Modeller | Öznitelik seçimi |
|---|---|---|---|---|
| Youmna Hawaj | 22040301162 | `YoumnaHawaj_22040301162_Dioriel_FET445_1.ipynb` | Kukla, Doğrusal Regresyon, Ridge, Random Forest, Gradient Boosting | Filtre: Mutual Information |
| Assia Abo Shar | 23040301135 | `AssiaAboShar_23040301135_Dioriel_FET445_1.ipynb` | Kukla, Karar Ağacı, k-NN, Random Forest, Extra Trees | Gömülü: Extra Trees önemi (SelectFromModel) |

## Araştırma sorusu

Bir elmasın satış fiyatı (USD), dokuz gözlemlenebilir özelliğinden (carat, cut, color, clarity, depth, table, x, y, z) ne kadar doğru tahmin edilebilir? Bu görevde hangi model ailesi en iyi sonucu verir?

## Temel sonuçlar

İki üye de aynı ortak bölmeyi, aynı 5 CV katını ve aynı dört ölçütü kullandı. MAE birincil ölçüttür.

| Nihai model | CV MAE (ort. ± SS) | Test MAE | Test RMSE | Test R² | Test MAPE |
|---|---|---|---|---|---|
| Kukla (eğitim ortalaması) | 3048.46 ± 18.24 | 2973.01 | 3899.89 | 0.000 | %186.99 |
| Random Forest, tüm öznitelikler (Üye A) | 273.44 ± 4.29 | 272.42 | 563.07 | 0.979 | %6.41 |
| Extra Trees, tüm öznitelikler (Üye B) | 269.45 ± 5.60 | 267.72 | 543.18 | 0.981 | %6.79 |

- Her iki nihai model de kukla modelin test MAE değerini yaklaşık %91 azalttı. Başarı ölçütü en az %20 idi.
- Ekip karşılaştırma tablosunun tamamı `00_Shared/Dioriel_Team_Comparison.md` dosyasındadır.

## Veri

- **Kaynak:** S. Agrawal, "Diamonds", Kaggle – https://www.kaggle.com/datasets/shivam2503/diamonds. Verinin özgün kaynağı ggplot2 R paketidir (H. Wickham).
- **Lisans:** Kaggle sayfasında "Unknown"; ggplot2 paketi MIT lisanslıdır.
- **Boyut:** 53.940 satır, 9 öznitelik ve hedef (`price`). Temizlik sonrası 53.920 satır kalır.
- **Depodaki konum:** Kullanılan veri seti depoda iki konumda bulunur (iki kopya aynı dosyadır):
  - `Youmna/01_Data/diamonds.csv`
  - `Asia/diamonds.csv`

  Dosya eksikse Kaggle'dan indirip bu iki konuma koyun.
- **Veri sözlüğü:** `Youmna/01_Data/A_Data_Dictionary.csv` ve `Asia/B_Data_Dictionary.csv`

## Klasör yapısı

```
dioriel-fet445/
├── README.md, requirements.txt
├── YoumnaHawaj_22040301162_Dioriel_FET445_ProjectReport.pdf     final raporu
├── YoumnaHawaj_22040301162_Dioriel_FET445_Presentation.pptx     sunum dosyası
├── YoumnaHawaj_22040301162_Dioriel_FET445_Presentation.mp4      sunum videosu
├── *_ProjectOutline.pdf                                          proje önerisi (iki üye)
├── 00_Shared/
│   ├── Dioriel_Split_Plan.csv             ortak eğitim/test bölmesi + 5 CV katı (row_hash ile)
│   └── Dioriel_Team_Comparison.(md|csv)   ekip karşılaştırma tablosu
├── Youmna/                                Üye A
│   ├── YoumnaHawaj_22040301162_Dioriel_FET445_1.ipynb
│   ├── A_Report.md, requirements.txt
│   ├── 01_Data/diamonds.csv
│   └── 02_EDA/ 03_Preprocessing/ 04_Models/ 05_Evaluation/ 06_Model_Analysis/   çıktı klasörleri
└── Asia/                                  Üye B
    ├── AssiaAboShar_23040301135_Dioriel_FET445_1.ipynb
    ├── B_Report.md, README.md, requirements.txt, diamonds.csv
    ├── B_*.csv
    └── B_Figures/
```

Model dosyaları (`.joblib`) boyutları nedeniyle depoya konmamıştır; not defterleri çalıştırıldığında yeniden üretilir.

## Sonuçları yeniden üretme

1. Ortamı kurun. Python 3.13 kullanın; sürümler `requirements.txt` dosyasında sabitlenmiştir:

   ```
   pip install -r requirements.txt
   ```

   Önemli sürümler: pandas 2.2.3, numpy 2.4.6, scikit-learn 1.6.1.

   **Not:** `StratifiedGroupKFold` çıktısı scikit-learn sürümüne göre değişebilir. Farklı bir sürümde A05'teki doğrulama hata verir.
2. `diamonds.csv` dosyasının yukarıdaki iki konumda olduğunu kontrol edin.
3. Üye A'nın not defterini baştan sona çalıştırın (A00 → A25).
   - Ortak bölme dosyası `00_Shared/Dioriel_Split_Plan.csv` oluşturulur.
   - A sonuçları `Youmna/` alt klasörlerine yazılır.
4. Üye B'nin not defterini baştan sona çalıştırın (B00 → B23).
   - Not defteri ortak bölme dosyasını okur ve `row_hash` ile doğrular.
5. Ekip tablosunu `00_Shared/` klasöründe bulabilirsiniz.

### Çalıştırma ortamı

- **Google Colab'da:** Drive bağlanır ve klasör `/content/drive/MyDrive/Veri Madenciliği/Dioriel` olarak alınır.
- **Yerelde:** Üye A'nın not defterini `Youmna/` klasöründen, Üye B'ninkini `Asia/` klasöründen çalıştırın (veya `DIORIEL_BASE_DIR` / `DIORIEL_B_BASE_DIR` ortam değişkenlerini bu klasörlere ayarlayın).

### Çalışma süresi ve tekrarlanabilirlik

- Tüm rastgelelik `random_state = 42` ile sabittir.
- Colab CPU'da topluluk modellerinin eğitimi kat başına yaklaşık 12–24 sn sürer.
- Her iki not defteri temiz çekirdekte hatasız çalıştırıldı. Üretilen bütün sonuç dosyaları kayıtlı çıktılarla birebir aynı çıktı.

## Değerlendirme protokolü (özet)

- **Bölme:** Test kümesi önce ayrıldı (`StratifiedGroupKFold`, fiyatın 10 dilimine göre katmanlı).
  - Aynı özniteliklere sahip kayıtlar aynı grupta tutuldu.
  - Eğitim kümesi 43.130, test kümesi 10.790 kayıttır.
- **Pipeline:** Doldurma, ölçekleme, sıralı kodlama ve öznitelik seçimi Pipeline içinde, her katın yalnızca eğitim kısmında öğrenildi.
- **Ayar:** Hiperparametreler yalnızca eğitim verisinde, GridSearchCV ile seçildi (refit = MAE).
- **Test kullanımı:** Test kümesi en sonda, yalnızca kukla model ve nihai model için bir kez kullanıldı.

## Sunum

- **YouTube:** https://youtu.be/j_VYeaj91Bk?si=LFPPiZipLx_tbvR4
- **Sunum dosyası:** `AssiaAboShar_23040301135_Dioriel_FET445_Presentation.pptx`
- **Video dosyası:** `AssiaAboShar_23040301135_Dioriel_FET445_Presentation.mp4` (< 100 MB)
