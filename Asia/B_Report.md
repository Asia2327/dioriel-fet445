# Üye B – Elmas Fiyat Tahmini: Modelleme Raporu

**Ekip:** Dioriel | **Ders:** Veri Madenciliği (FET445) | **Rota:** Regresyon
**Üye:** Assia Abo Shar (23040301135) | **Öznitelik seçim yolu:** Gömülü (Extra Trees önemi, SelectFromModel)

Bu belge `B_Random_Forest.ipynb` not defterinin (B00–B23) sonuç dosyalarından üretilmiştir. Önceki sürüm (ayrı bölme, yalnızca Random Forest) `_Yedek_Eski_Protokol_20261218` klasöründe saklanmaktadır; o sürümün sonuçları ortak protokolle karşılaştırılamaz.

## 1. Veri ve protokol
Ortak temizleme (20 geçersiz kayıt silindi, 53.920 kayıt; tekrarlı ve olağan dışı kayıtlar korundu), `00_Shared/Dioriel_Split_Plan.csv` ile ortak eğitim/test bölmesi (43.130 / 10.790) ve 5 CV katı, ortak ön işleme (doldurma, standartlaştırma, sıralı kodlama) ve dört ölçüt (MAE birincil, RMSE, R², MAPE). Hiperparametreler yalnızca eğitim verisinde GridSearchCV ile ayarlanmış, test kümesi en sonda bir kez kullanılmıştır.

## 2. Modeller
Kukla: DummyRegressor (ortalama). Temel: Decision Tree, k-NN. Topluluk: Random Forest, Extra Trees. Ağaç ve k-NN modelleri log(fiyat) ile eğitilmiş, tahminler dolara çevrilmiştir.

## 3. Öznitelik seçimi ve CV sonuçları
Kukla modelin CV MAE değeri 3048.46 USD'dir; bütün gerçek modeller bu alt sınırın çok altındadır. En düşük CV MAE Extra Trees (Tüm Öznitelikler) ile elde edilmiştir: 269.45 ± 5.60 USD (RMSE 533.93 USD, R² 0.982, MAPE %6.83); kukla modele göre CV kazancı: %91.16.

**Tüm öznitelikler ve gömülü seçim karşılaştırması:**

- Decision Tree: tüm öznitelikler 323.95 ± 4.59 USD; gömülü seçim (7 öznitelik) 321.84 ± 2.35 USD
- k-NN: tüm öznitelikler 363.50 ± 5.54 USD; gömülü seçim (7 öznitelik) 305.04 ± 5.82 USD
- Random Forest: tüm öznitelikler 271.79 ± 5.09 USD; gömülü seçim (7 öznitelik) 274.72 ± 5.23 USD
- Extra Trees: tüm öznitelikler 269.45 ± 5.60 USD; gömülü seçim (7 öznitelik) 272.39 ± 4.95 USD

**Gömülü seçimde k değerleri:**

- Decision Tree: k=5 için en iyi CV MAE 552.95 USD, k=7 için 321.84 USD; seçilen: 7 öznitelik (carat, x, y, z, cut, color, clarity)
- k-NN: k=5 için en iyi CV MAE 531.29 USD, k=7 için 305.04 USD; seçilen: 7 öznitelik (carat, x, y, z, cut, color, clarity)
- Random Forest: k=5 için en iyi CV MAE 532.16 USD, k=7 için 274.72 USD; seçilen: 7 öznitelik (carat, x, y, z, cut, color, clarity)
- Extra Trees: k=5 için en iyi CV MAE 527.27 USD, k=7 için 272.39 USD; seçilen: 7 öznitelik (carat, x, y, z, cut, color, clarity)

Gömülü seçim Decision Tree ve k-NN modellerinde hatayı azaltmıştır; topluluk modellerinde seçim ile tüm öznitelikler arasındaki fark katlar arası standart sapmanın altındadır (Random Forest: +2.93 USD, Extra Trees: +2.94 USD). k-NN'de mesafe ağırlıklı model eğitim kayıtlarını birebir hatırladığı için eğitim hatası yapısal olarak sıfıra yakındır; bu fark aşırı öğrenme ölçüsü olarak yorumlanmamalıdır. Ağaç modellerinde eğitim–CV farkı en fazla Random Forest modelindedir (168.37 USD).

## 4. Karşılaştırma tablosu
| Model | Alt Küme | Öznitelik Sayısı | Hedef Ölçeği | CV MAE ± SS | Test MAE | CV RMSE ± SS | Test RMSE | CV R2 ± SS | Test R2 | CV MAPE ± SS | Test MAPE | Eğitim Süresi (sn/kat) | MAE Farkı (CV - Eğitim) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Extra Trees | Tüm Öznitelikler | 9 | log | 269.45 ± 5.60 ★ | 267.72 ★ | 533.93 ± 17.17 ★ | 543.18 ★ | 0.982 ± 0.001 ★ | 0.981 ★ | 6.83 ± 0.05 | 6.79 ★ | 11.585 | 128.78 |
| Random Forest | Tüm Öznitelikler | 9 | log | 271.79 ± 5.09 | — | 547.81 ± 15.71 | — | 0.981 ± 0.001 | — | 6.48 ± 0.05 ★ | — | 23.755 | 168.37 |
| Extra Trees | Gömülü (Extra Trees önemi) | 7 | log | 272.39 ± 4.95 | — | 539.09 ± 18.40 | — | 0.982 ± 0.001 | — | 6.86 ± 0.08 | — | 19.031 | 126.53 |
| Random Forest | Gömülü (Extra Trees önemi) | 7 | log | 274.72 ± 5.23 | — | 548.52 ± 17.41 | — | 0.981 ± 0.001 | — | 6.58 ± 0.08 | — | 23.319 | 124.61 |
| k-NN | Gömülü (Extra Trees önemi) | 7 | log | 305.04 ± 5.82 | — | 605.90 ± 23.33 | — | 0.977 ± 0.002 | — | 7.96 ± 0.47 | — | 10.003 | 303.99 |
| Decision Tree | Gömülü (Extra Trees önemi) | 7 | log | 321.84 ± 2.35 | — | 634.13 ± 12.37 | — | 0.975 ± 0.001 | — | 8.09 ± 0.05 | — | 10.394 | 61.43 |
| Decision Tree | Tüm Öznitelikler | 9 | log | 323.95 ± 4.59 | — | 638.11 ± 13.33 | — | 0.975 ± 0.001 | — | 8.16 ± 0.07 | — | 0.326 | 64.64 |
| k-NN | Tüm Öznitelikler | 9 | log | 363.50 ± 5.54 | — | 689.34 ± 19.55 | — | 0.970 ± 0.002 | — | 10.29 ± 0.09 | — | 0.209 | 362.97 |
| DummyRegressor | Referans | 0 | USD | 3048.46 ± 18.24 | 2973.01 | 4008.79 ± 37.59 | 3899.89 | -0.000 ± 0.000 | -0.000 | 188.99 ± 2.14 | 186.99 | 0.162 | 0.12 |

En iyi sonuç Extra Trees (Tüm Öznitelikler) ile elde edilmiştir: CV MAE 269.45 ± 5.60 USD, test MAE 267.72 USD. Kukla modele göre kazanç CV'de %91.16, test kümesinde %90.99'dir. En iyi CV MAE değerlerine göre sıralama (USD): Extra Trees (269.45) < Random Forest (271.79) < k-NN (305.04) < Decision Tree (321.84) < DummyRegressor (3048.46). Topluluk modelleri temel modellerden belirgin biçimde daha başarılıdır; gömülü öznitelik seçimi topluluk modellerinde sonucu yalnızca standart sapma düzeyinde değiştirmiştir. Seçilen modelde eğitim MAE 140.67 USD, CV MAE 269.45 USD'dir (fark 128.78 USD); bu fark bir miktar aşırı öğrenmeye işaret eder, ancak test hatası CV hatasından yüksek olmadığı için genelleme başarısı korunmuştur.

## 5. Nihai model ve test
Seçim kuralı test sonuçları görülmeden önce belirlenmiştir (en düşük CV MAE). Nihai model Extra Trees (Tüm Öznitelikler) olmuştur: 9 öznitelik, hedef ölçeği log, ayarlar: max_depth=16, max_features=1.0, n_estimators=100. İkinci sıradaki aday Random Forest (Tüm Öznitelikler) olup CV MAE değeri 271.79 USD'dir; fark 2.34 USD; bu fark katlar arası standart sapmadan küçüktür, yani iki aday pratikte eşdeğerdir.

Test kümesi (10790 kayıt) yalnızca bu hücrede ve yalnızca iki model için kullanılmıştır. Nihai model (Extra Trees, Tüm Öznitelikler) test kümesinde MAE 267.72 USD, RMSE 543.18 USD, R² 0.981 ve MAPE %6.79 değerlerine ulaşmıştır. Kukla modelin test MAE değeri 2973.01 USD'dir; iyileşme %90.99 olup en az %20 başarı ölçütü karşılanmıştır. Test MAE, CV MAE değerine (269.45 ± 5.60 USD) yakındır; CV tahmini test performansını iyi temsil etmiştir. Bu sonuçlara bakılarak model veya hiperparametre değiştirilmemiştir.

## 6. Öznitelik önemi
En yüksek permütasyon önemleri: y (1276 USD), carat (1057 USD), x (858 USD), clarity (658 USD). En düşük önemler: cut (17.5 USD), table (3.6 USD), depth (1.1 USD). carat, x, y ve z aynı fiziksel bilgiyi (taşın büyüklüğü) taşıdığı için model bu bilgiyi bu değişkenlerden herhangi biri üzerinden kullanabilir; bu nedenle tek bir boyut değişkeninin yüksek önemi büyüklük bilgisinin önemi olarak okunmalıdır. Büyüklük dışında fiyatı en çok clarity (658 USD) ve color (433 USD) belirlemektedir. Hesap, nihai modelin aynı ayarlarla kat eğitim verisinde yeniden eğitilmiş bir kopyasıyla yapılmıştır; nedensel yorum sağlamaz ve model seçimini değiştirmez.

## 7. Hata analizi
| Bant | Adet | MAE | Ortalama_Artık | RMSE | MAPE (%) |
|---|---|---|---|---|---|
| (0, 1000] | 2879 | 48.76 | -9.44 | 61.39 | 7.03 |
| (1000, 2500] | 2599 | 100.12 | -4.98 | 143.12 | 6.17 |
| (2500, 5000] | 2393 | 256.11 | -47.52 | 368.2 | 6.99 |
| (5000, 10000] | 1939 | 466.06 | 13.58 | 694.32 | 6.73 |
| (10000, 20000] | 980 | 991.36 | 268.69 | 1377.76 | 7.31 |

Ortalama artık hata +12.59 USD, medyan artık hata +1.15 USD'dir; tipik bir elmas için belirgin bir sistematik yanlılık yoktur. Mutlak hatası 100, 500 ve 1000 USD'nin altında olan test kayıtlarının oranı sırasıyla %50.5, %85.6 ve %94.3'dir. MAE fiyatla birlikte artmaktadır ((0, 1000] USD: 48.76 USD; (10000, 20000] USD: 991.36 USD); buna karşılık MAPE bütün bantlarda %6.17–%7.31 aralığındadır, yani göreli doğruluk fiyat düzeyinden büyük ölçüde bağımsızdır. En pahalı bantta ortalama artık +268.69 USD'dir (model pahalı taşları ortalamada düşük tahmin etmektedir). Artık hata saçılım grafiğinde yayılım tahmin edilen fiyatla birlikte genişlemektedir. En büyük 10 hatanın 9 tanesi 1.5 karat ve üzerindeki taşlardadır; en büyük hata 2.06 karatlık Premium / H / SI2 taşta görülmüştür (gerçek 16098 USD, tahmin 6024 USD). Veri setinde bu farkları açıklayabilecek ek bilgi (sertifika, floresans, simetri) bulunmamaktadır.

## 8. Sınırlılıklar
- Veri tek kaynaktan gelir ve 2007 dolaylarındaki fiyatları yansıtır.
- Veri seti yalnızca 9 özgün öznitelik içerir.
- carat, x, y ve z yüksek korelasyonludur; önem değerleri bu değişkenler arasında paylaşılır.
- Arama uzayı küçük tutulmuştur; CV skorları aynı katlarda ayar seçildiği için bir miktar iyimser olabilir.
- Önceki sürümde ayrı bir test bölmesinin sonuçları incelenmiştir.

## 9. Katkı beyanı
Assia Abo Shar: veri analizi, Random Forest modeli ve hiperparametre optimizasyonu çalışmasının ilk sürümü, gömülü öznitelik seçim yolunun belirlenmesi. Not defterinin ortak protokole uyarlanması ve eksik bölümlerin (ek modeller, ortak bölme, değerlendirme, yorumlar) eklenmesi Üye A (Youmna Hawaj) ile birlikte yapılmıştır.
