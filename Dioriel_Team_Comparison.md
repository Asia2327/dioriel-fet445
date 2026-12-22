# Dioriel – Ekip Karşılaştırma Tablosu (Modelleme Aşaması)

Bu tablo, iki üyenin not defterlerinin kaydedilmiş sonuç dosyalarından (`Youmna/05_Evaluation/A_Model_Comparison.csv`, `Asia/B_Model_Comparison.csv`) otomatik olarak üretilmiştir. İki üye aynı temizlenmiş veriyi (53.920 kayıt), `00_Shared/Dioriel_Split_Plan.csv` dosyasındaki aynı eğitim/test bölmesini (43.130 / 10.790) ve aynı 5 CV katını, aynı ön işleme adımlarını ve aynı dört ölçütü kullanmıştır (MAE birincil). İki üyenin kukla model sonuçları birebir aynıdır (CV MAE 3048.46 USD); bu, ortak protokolün doğru uygulandığını gösterir. CV ölçütleri ortalama ± standart sapmadır. Test ölçütleri her üyenin kukla modeli ve CV ile önceden seçilen nihai modeli için bir kez hesaplanmıştır; diğer satırlarda "—" yer alır. ★ her ölçütteki en iyi değeri gösterir.

## Zorunlu ekip tablosu

| Üye | Öznitelik Seçim Yolu | Model | Öznitelik Sayısı | CV MAE ± SS | Test MAE | CV RMSE ± SS | Test RMSE | CV R2 ± SS | Test R2 | CV MAPE ± SS | Test MAPE | Eğitim Süresi (sn/kat) | MAE Farkı (CV - Eğitim) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Assia Abo Shar | Ortak referans (tüm öznitelikler) | Extra Trees | 9 | 269.45 ± 5.60 ★ | 267.72 ★ | 533.93 ± 17.17 ★ | 543.18 ★ | 0.982 ± 0.001 ★ | 0.981 ★ | 6.83 ± 0.05 | 6.79 | 11.59 | 128.78 |
| Assia Abo Shar | Ortak referans (tüm öznitelikler) | Random Forest | 9 | 271.79 ± 5.09 | — | 547.81 ± 15.71 | — | 0.981 ± 0.001 | — | 6.48 ± 0.05 ★ | — | 23.75 | 168.37 |
| Assia Abo Shar | Gömülü: Extra Trees önemi (SelectFromModel) | Extra Trees | 7 | 272.39 ± 4.95 | — | 539.09 ± 18.40 | — | 0.982 ± 0.001 | — | 6.86 ± 0.08 | — | 19.03 | 126.53 |
| Youmna Hawaj | Ortak referans (tüm öznitelikler) | Random Forest | 9 | 273.44 ± 4.29 | 272.42 | 555.19 ± 18.29 | 563.07 | 0.981 ± 0.002 | 0.979 | 6.48 ± 0.05 | 6.41 ★ | 23.84 | 132.68 |
| Assia Abo Shar | Gömülü: Extra Trees önemi (SelectFromModel) | Random Forest | 7 | 274.72 ± 5.23 | — | 548.52 ± 17.41 | — | 0.981 ± 0.001 | — | 6.58 ± 0.08 | — | 23.32 | 124.61 |
| Youmna Hawaj | Filtre: Mutual Information | Random Forest | 7 | 275.00 ± 4.38 | — | 557.33 ± 18.09 | — | 0.981 ± 0.002 | — | 6.49 ± 0.05 | — | 18.85 | 127.66 |
| Youmna Hawaj | Ortak referans (tüm öznitelikler) | Gradient Boosting | 9 | 295.64 ± 3.94 | — | 572.69 ± 11.19 | — | 0.980 ± 0.001 | — | 7.55 ± 0.05 | — | 15.6 | 7.59 |
| Youmna Hawaj | Filtre: Mutual Information | Gradient Boosting | 7 | 298.51 ± 4.05 | — | 576.04 ± 11.01 | — | 0.979 ± 0.001 | — | 7.61 ± 0.05 | — | 13.34 | 7.57 |
| Assia Abo Shar | Gömülü: Extra Trees önemi (SelectFromModel) | k-NN | 7 | 305.04 ± 5.82 | — | 605.90 ± 23.33 | — | 0.977 ± 0.002 | — | 7.96 ± 0.47 | — | 10.0 | 303.99 |
| Assia Abo Shar | Gömülü: Extra Trees önemi (SelectFromModel) | Decision Tree | 7 | 321.84 ± 2.35 | — | 634.13 ± 12.37 | — | 0.975 ± 0.001 | — | 8.09 ± 0.05 | — | 10.39 | 61.43 |
| Assia Abo Shar | Ortak referans (tüm öznitelikler) | Decision Tree | 9 | 323.95 ± 4.59 | — | 638.11 ± 13.33 | — | 0.975 ± 0.001 | — | 8.16 ± 0.07 | — | 0.33 | 64.64 |
| Assia Abo Shar | Ortak referans (tüm öznitelikler) | k-NN | 9 | 363.50 ± 5.54 | — | 689.34 ± 19.55 | — | 0.970 ± 0.002 | — | 10.29 ± 0.09 | — | 0.21 | 362.97 |
| Youmna Hawaj | Ortak referans (tüm öznitelikler) | Ridge Regression | 9 | 808.47 ± 15.60 | — | 1361.47 ± 289.60 | — | 0.879 ± 0.059 | — | 43.68 ± 0.41 | — | 0.22 | 4.96 |
| Youmna Hawaj | Ortak referans (tüm öznitelikler) | Linear Regression | 9 | 808.47 ± 15.62 | — | 1362.12 ± 290.90 | — | 0.879 ± 0.060 | — | 43.68 ± 0.41 | — | 0.42 | 4.97 |
| Youmna Hawaj | Filtre: Mutual Information | Ridge Regression | 7 | 809.20 ± 14.48 | — | 1337.33 ± 239.29 | — | 0.885 ± 0.047 | — | 43.73 ± 0.39 | — | 4.21 | 4.33 |
| Youmna Hawaj | Filtre: Mutual Information | Linear Regression | 7 | 809.20 ± 14.50 | — | 1337.84 ± 240.31 | — | 0.884 ± 0.048 | — | 43.73 ± 0.39 | — | 4.55 | 4.34 |
| Youmna Hawaj | — | DummyRegressor | 0 | 3048.46 ± 18.24 | 2973.01 | 4008.79 ± 37.59 | 3899.89 | -0.000 ± 0.000 | -0.000 | 188.99 ± 2.14 | 186.99 | 0.48 | 0.12 |
| Assia Abo Shar | — | DummyRegressor | 0 | 3048.46 ± 18.24 | 2973.01 | 4008.79 ± 37.59 | 3899.89 | -0.000 ± 0.000 | -0.000 | 188.99 ± 2.14 | 186.99 | 0.16 | 0.12 |

## Genel olarak en iyi kombinasyon

En düşük CV MAE, **Assia Abo Shar – Extra Trees (Ortak referans (tüm öznitelikler), 9 öznitelik)** ile elde edilmiştir: 269.45 ± 5.60 USD. İlk üç kombinasyonun CV MAE değerleri arasındaki fark 2.94 USD'dir; katlar arası standart sapma ortalaması yaklaşık 5.2 USD'dir. Fark standart sapmanın iki katından küçük olduğu için en iyi kombinasyonlar pratikte eşdeğer kabul edilmelidir.

Üyelerin nihai modelleri test kümesinde şu sonuçları vermiştir:

- **Üye A (Youmna Hawaj):** Random Forest (Tüm Öznitelikler) – test MAE 272.42 USD, RMSE 563.07, R² 0.979, MAPE %6.41.
- **Üye B (Assia Abo Shar):** Extra Trees (Tüm Öznitelikler) – test MAE 267.72 USD, RMSE 543.18, R² 0.981, MAPE %6.79.
- **Kukla model:** test MAE 2973.01 USD. Her iki nihai model de en az %20 başarı ölçütünü büyük farkla karşılamaktadır.

**Neden kazandı?** Fiyat ile taşın büyüklüğü arasındaki ilişki doğrusal değildir ve kalite değişkenleriyle (clarity, color) etkileşim içerir. Çok sayıda derin ağacın ortalamasını alan topluluk modelleri (Random Forest, Extra Trees) bu eşik ve etkileşim yapılarını yakalarken tek ağacın varyansını azaltır. Log hedef dönüşümü, pahalı taşlardaki büyük dolar hatalarının eğitimi domine etmesini önler. Doğrusal modeller (Üye A) CV MAE 808–809 USD, karar ağacı ve k-NN (Üye B) 305–363 USD düzeyinde kalmıştır.

**Öznitelik seçim yolları:** Mutual Information (Üye A, filtre) ve Extra Trees önemiyle gömülü seçim (Üye B), tüm öznitelikli ortak referansa göre topluluk modellerinde belirgin bir kazanç sağlamamıştır; farklar katlar arası standart sapmanın altındadır. İki yöntem de aynı öznitelikleri (depth, table) dışarıda bırakmıştır; farklı aileden iki yöntemin aynı sonuca ulaşması, bu özniteliklerin fiyat hakkında ek bilgi taşımadığını destekler.

## Ekip raporu için açık noktalar

- Final raporu öğretim üyesinin Word şablonuna aktarılmalıdır (şablon ekip klasöründe bulunamadı).
- Veri seti 9 özgün öznitelik içerir; 15–20 öznitelik koşulu için öğretim üyesi onayı belgelenmelidir.
- Protokol güncellenmeden önce iki üye de eski test bölmelerinin sonuçlarını incelemiştir; bu durum sınırlılık olarak raporlanmalıdır.
- Katkı beyanları: Üye B'nin not defteri ortak protokole Üye A ile birlikte uyarlanmıştır; bu durum katkı bölümünde açıkça belirtilmelidir.
