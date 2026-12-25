# Üye A – Elmas Fiyat Tahmini: Modelleme Raporu

**Ekip:** Dioriel | **Ders:** Veri Madenciliği (FET445) | **Rota:** Regresyon
**Üye:** Youmna Hawaj (22040301162) | **Öznitelik seçim yolu:** Mutual Information (filtre)

Bu belge, `A_Linear_Regression.ipynb` not defterinin (A00–A25) çıktılarından üretilmiş üye raporudur. Bütün sayılar `05_Evaluation`, `03_Preprocessing` ve `06_Model_Analysis` klasörlerindeki sonuç dosyalarından okunmuştur. Ekip raporu için taslak niteliğindedir.

## 1. Veri seti
Veri, ggplot2 R paketiyle dağıtılan `diamonds` veri setidir [2]. Veriyi derleyen H. Wickham, kayıtları Şubat 2007'de diamondse.info sitesinden otomatik olarak topladığını belirtmiştir [3]. Projede kullanılan CSV dosyası, S. Agrawal tarafından Kaggle'da paylaşılan kopyadır [1]; Kaggle sayfasında lisans "Unknown" olarak görünmektedir. ggplot2 paketi MIT lisansı ile dağıtılmaktadır.

- Her satır bir elması temsil eder. Ham veri 53.940 satır ve 11 sütundur (indeks + 9 öznitelik + hedef). Hedef değişken `price` (USD) olup 326–18.823 USD aralığındadır.
- Öznitelikler: carat, depth, table, x, y, z (sayısal) ve cut, color, clarity (sıralı kategorik). Eksik değer yoktur. `Unnamed: 0` indeks sütunu dışarıda bırakılmıştır; hedefi sızdıran bir sütun yoktur.
- Temizleme: fiziksel olarak geçersiz 20 kayıt (x, y veya z = 0) silinmiştir; 53.920 kayıt kalmıştır. Yinelenen kayıtlar ve olağan dışı ölçümlü 3 kayıt (y veya z ≥ 30 mm) ortak kural gereği korunmuştur.

## 2. Ortak değerlendirme protokolü
- Bölme: fiyat aralıklarına göre katmanlı ve özdeş öznitelikli kayıtları aynı kümede tutan grup tabanlı bölme; eğitim 43.130, test 10.790 kayıt (random_state=42). Eğitim kümesinde 5 katlı CV. İndeksler `00_Shared/Dioriel_Split_Plan.csv` dosyasında saklanır.
- Ölçütler: MAE (birincil), RMSE, R², MAPE. CV sonuçları ortalama ± standart sapma olarak verilir.
- Ön işleme (Pipeline içinde, her katta yeniden fit edilir): medyan / en sık değer ile doldurma, sıralı kodlama, sayısal özniteliklerde standartlaştırma.
- Hiperparametreler yalnızca eğitim verisinde GridSearchCV ile ayarlanmıştır (31 aday, 155 fit). Test kümesi en sonda, yalnızca kukla model ve CV ile seçilen nihai model için bir kez kullanılmıştır.

## 3. Öznitelik seçimi (Mutual Information)
Katların ortalama MI skorlarına göre sıralama şöyledir: carat (1.89), y (1.46), x (1.45), z (1.41), clarity (0.34), color (0.26), cut (0.09), table (0.05), depth (0.03). En bilgilendirici öznitelikler taşın büyüklüğünü ölçen carat ve boyut değişkenleridir. Seçim 5 katın tamamında aynıdır: her öznitelik ya bütün katlarda seçilmiş ya da hiçbir katta seçilmemiştir; yani seçim kararlıdır. table ve depth k=7 seçiminde hiçbir katta seçilmemiştir. color ve cut yalnızca k=7 ile seçilmektedir.

- Linear Regression: k=5 için en iyi CV MAE 869.61 USD, k=7 için 809.20 USD
- Ridge Regression: k=5 için en iyi CV MAE 869.54 USD, k=7 için 809.20 USD
- Random Forest: k=5 için en iyi CV MAE 528.93 USD, k=7 için 275.00 USD
- Gradient Boosting: k=5 için en iyi CV MAE 536.37 USD, k=7 için 298.51 USD

CV sonucunda MI deneylerinde seçilen k değeri: 7. Seçilen öznitelikler (7 adet): carat, x, y, z, cut, color, clarity. MI her özniteliği tek tek puanladığı için birbirinin tekrarı olan carat, x, y ve z birlikte seçilmiştir; bu, yöntemin A17'de belirtilen sınırlılığıdır.

## 4. Modeller ve karşılaştırma tablosu
Kukla model: DummyRegressor (ortalama). Temel modeller: Linear Regression, Ridge. Topluluk modelleri: Random Forest, Gradient Boosting. Her gerçek model hem tüm özniteliklerle hem de MI alt kümesiyle denenmiştir.

| Model | Alt Küme | Öznitelik Sayısı | Hedef Ölçeği | CV MAE ± SS | CV RMSE ± SS | CV R2 ± SS | CV MAPE ± SS | Test MAE | Test RMSE | Test R2 | Test MAPE | Eğitim Süresi (sn/kat) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Random Forest | Tüm Öznitelikler | 9 | log1p | 273.44 ± 4.29 ★ | 555.19 ± 18.29 ★ | 0.981 ± 0.002 ★ | 6.48 ± 0.05 ★ | 272.42 ★ | 563.07 ★ | 0.979 ★ | 6.41 ★ | 23.836 |
| Random Forest | Mutual Information | 7 | log1p | 275.00 ± 4.38 | 557.33 ± 18.09 | 0.981 ± 0.002 | 6.49 ± 0.05 | — | — | — | — | 18.845 |
| Gradient Boosting | Tüm Öznitelikler | 9 | log1p | 295.64 ± 3.94 | 572.69 ± 11.19 | 0.980 ± 0.001 | 7.55 ± 0.05 | — | — | — | — | 15.601 |
| Gradient Boosting | Mutual Information | 7 | log1p | 298.51 ± 4.05 | 576.04 ± 11.01 | 0.979 ± 0.001 | 7.61 ± 0.05 | — | — | — | — | 13.342 |
| Ridge Regression | Tüm Öznitelikler | 9 | USD | 808.47 ± 15.60 | 1361.47 ± 289.60 | 0.879 ± 0.059 | 43.68 ± 0.41 | — | — | — | — | 0.221 |
| Linear Regression | Tüm Öznitelikler | 9 | USD | 808.47 ± 15.62 | 1362.12 ± 290.90 | 0.879 ± 0.060 | 43.68 ± 0.41 | — | — | — | — | 0.419 |
| Ridge Regression | Mutual Information | 7 | USD | 809.20 ± 14.48 | 1337.33 ± 239.29 | 0.885 ± 0.047 | 43.73 ± 0.39 | — | — | — | — | 4.211 |
| Linear Regression | Mutual Information | 7 | USD | 809.20 ± 14.50 | 1337.84 ± 240.31 | 0.884 ± 0.048 | 43.73 ± 0.39 | — | — | — | — | 4.552 |
| DummyRegressor | Referans | 0 | USD | 3048.46 ± 18.24 | 4008.79 ± 37.59 | -0.000 ± 0.000 | 188.99 ± 2.14 | 2973.01 | 3899.89 | -0.000 | 186.99 | 0.48 |

★ ilgili ölçütteki en iyi değeri gösterir. Test ölçütleri yalnızca kukla model ve nihai model için hesaplanmıştır.

En iyi sonuç Random Forest (Tüm Öznitelikler) ile elde edilmiştir: CV MAE 273.44 ± 4.29 USD, test MAE 272.42 USD. Kukla modele göre kazanç CV'de %91.03, test kümesinde %90.84 olup en az %20 başarı ölçütü karşılanmıştır. Bütün gerçek modeller kukla modeli geçmiştir; en iyi CV MAE değerlerine göre sıralama (USD): Random Forest (273.44) < Gradient Boosting (295.64) < Ridge Regression (808.47) < Linear Regression (808.47) < DummyRegressor (3048.46). Mutual Information ile seçilen 7 öznitelikli alt küme, tüm özniteliklerle pratikte aynı sonucu vermiştir (Random Forest: 275.00 ve 273.44 USD; fark katlar arası standart sapmanın altındadır). Eğitim–CV MAE farkı doğrusal modellerde en fazla 4.97 USD iken Random Forest deneyinde 132.68 USD'dir; bu model eğitim verisini kısmen ezberlemektedir, ancak test hatası CV hatasından yüksek olmadığı için bu aşırı öğrenme genelleme başarısını bozmamıştır.

## 5. Nihai model ve test sonucu
Seçim kuralı test sonuçları görülmeden önce belirlenmiştir (en düşük CV MAE). Bu kurala göre nihai model Random Forest (Tüm Öznitelikler) olmuştur: 9 öznitelik, hedef ölçeği log1p, ayarlar: max_depth=18, n_estimators=80. İkinci sıradaki aday Random Forest (Mutual Information) olup CV MAE değeri 275.00 USD'dir; aradaki fark 1.56 USD'dir. Bu fark, katlar arası standart sapmadan küçüktür; iki aday pratikte eşdeğerdir ve kurala göre en düşük ortalamaya sahip olan seçilmiştir.

Test kümesi (10790 kayıt) yalnızca bu hücrede ve yalnızca iki model için kullanılmıştır. Nihai model (Random Forest, Tüm Öznitelikler) test kümesinde MAE 272.42 USD, RMSE 563.07 USD, R² 0.979 ve MAPE %6.41 değerlerine ulaşmıştır. Kukla modelin test MAE değeri 2973.01 USD'dir; iyileşme %90.84 olup proje önerisindeki en az %20 başarı ölçütü karşılanmıştır. Test MAE (272.42 USD), CV MAE değerine (273.44 ± 4.29 USD) yakındır; CV tahmini test performansını iyi temsil etmiştir. Bu sonuçlara bakılarak model veya hiperparametre değiştirilmemiştir.

## 6. Öznitelik önemi
Permütasyon önemi, bir özniteliğin değerleri karıştırıldığında doğrulama MAE'sinin kaç dolar arttığını gösterir (eğitim kümesinin son CV katından alınan örneklem, 5 tekrar). En yüksek önemler sırasıyla: y (2993 USD), clarity (642 USD), carat (453 USD), color (428 USD). En düşük önemler: cut (13.7 USD), depth (6.1 USD), table (5.1 USD). carat, x, y ve z aynı fiziksel bilgiyi (taşın büyüklüğü) taşıdığı için model bu bilgiyi bu değişkenlerden herhangi biri üzerinden kullanabilir; bu nedenle y değişkeninin yüksek önemi tek bir ölçünün değil, büyüklük bilgisinin önemi olarak okunmalıdır. Büyüklük değişkenleri dışında fiyatı en çok clarity (642 USD) ve color (428 USD) belirlemektedir. Bu hesap, nihai modelin aynı ayarlarla kat eğitim verisinde yeniden eğitilmiş bir kopyasıyla yapılmıştır; nedensel bir yorum sağlamaz ve model seçimini değiştirmez.

| Öznitelik | MAE Artışı (USD) | Standart Sapma |
|---|---|---|
| y | 2992.87 | 34.55 |
| clarity | 641.54 | 16.64 |
| carat | 453.06 | 5.59 |
| color | 428.48 | 9.36 |
| x | 95.49 | 1.48 |
| z | 90.46 | 2.06 |
| cut | 13.70 | 0.86 |
| depth | 6.07 | 1.26 |
| table | 5.12 | 0.77 |

## 7. Hata analizi
Ortalama artık hata +11.27 USD, medyan artık hata +3.28 USD'dir. Ortalamanın pozitif olması, modelin ortalamada fiyatı bir miktar düşük tahmin ettiğini gösterir; medyanın sıfıra yakın olması ise tipik bir elmas için belirgin bir sistematik yanlılık olmadığını gösterir. RMSE'nin (563.07 USD) MAE'nin (272.42 USD) yaklaşık 2.1 katı olması, az sayıda büyük hatanın bulunduğuna işaret eder.

| Fiyat Aralığı (USD) | Gözlem Sayısı | MAE | Ortalama Artık | RMSE | MAPE (%) |
|---|---|---|---|---|---|
| 0-1.000 | 2879 | 37.00 | -8.16 | 53.66 | 5.34 |
| 1.000-3.000 | 3175 | 118.44 | -13.29 | 181.04 | 6.28 |
| 3.000-6.000 | 2486 | 307.61 | -26.86 | 434.28 | 7.05 |
| 6.000-10.000 | 1270 | 538.47 | -16.55 | 799.90 | 6.99 |
| 10.000+ | 980 | 1028.87 | 280.63 | 1438.22 | 7.57 |

MAE fiyatla birlikte artmaktadır (0-1.000 USD: 37.00 USD; 10.000+ USD: 1028.87 USD). Buna karşılık MAPE bütün gruplarda %5.34–%7.57 aralığında kalır; model göreli olarak her fiyat düzeyinde benzer doğruluktadır. 10.000+ USD grubunda ortalama artık +280.63 USD'dir; model en pahalı elmasları ortalamada düşük tahmin etmektedir.

**Tipik büyük hatalar:** Mutlak hatası en büyük 10 kaydın 8 tanesi 1.5 karat ve üzerindeki taşlardır ve 6 tanesinde model fiyatı düşük tahmin etmiştir. En büyük hata 2.06 karatlık, Premium / H / SI2 özellikli taştadır: gerçek fiyat 16098 USD, tahmin 3937 USD (mutlak hata 12161 USD). Büyük hatalar, fiziksel özellikleri benzer olduğu hâlde fiyatı çok farklı olan büyük taşlarda ortaya çıkmaktadır; veri setinde bu farkı açıklayabilecek ek bilgi (ör. sertifika, floresans, simetri) bulunmamaktadır.

## 8. İşe yaramayan denemeler
1. Log hedefli doğrusal modeller, olağan dışı ölçümlü kayıtlar nedeniyle bir CV katında anlamsız büyüklükte tahminler üretmiş ve elenmiştir (A19).
2. Ridge düzenlileştirmesi doğrusal regresyona göre kazanç sağlamamıştır (808.47 ve 808.47 USD).
3. MI ile k=5 seçimi, color ve cut değişkenlerini dışarıda bıraktığı için k=7 seçimine göre daha yüksek hata vermiştir (A20).
4. Sınırlı arama uzayındaki Gradient Boosting (en iyi CV MAE 295.64 USD), Random Forest'ın (273.44 USD) gerisinde kalmıştır.

Log hedefli doğrusal model 4 katın 4 tanesinde ham hedefli modelden daha düşük MAE vermiştir (476–495 USD; ham hedefte 789–817 USD). Ancak doğrulama MAE değeri 5. katta 3.37e+13 USD düzeyine çıkmıştır. Bu katın doğrulama kısmında y veya z değeri 30 mm ve üzerinde olan 2 olağan dışı kayıt vardır; diğer katların doğrulama kısımlarında bu kayıtlardan 0 tane bulunur. Doğrusal model bu uç ölçümlerde log ölçeğinde çok büyük bir değer üretir ve tahmin `expm1` ile dolara çevrildiğinde anlamsız biçimde büyür.

**Karar:** Seçim ortalama CV MAE'ye göre yapıldığı için log hedefli doğrusal adaylar elenmiş ve doğrusal modellerde ham fiyat hedefi seçilmiştir. Bu deneme, log dönüşümünün doğrusal modellerde uç ölçümlere karşı kırılgan olduğunu gösterir. Ağaç tabanlı modeller girdileri eşik değerleriyle böldüğü için aynı kayıtlardan bu şekilde etkilenmez. Olağan dışı ölçümlü kayıtların ortak temizleme kuralında nasıl ele alınacağı ekipçe kararlaştırılmalıdır.

## 9. Sınırlılıklar
- Veri tek bir kaynaktan gelmektedir ve 2007 dolaylarındaki fiyatları yansıtır; güncel piyasaya genellenemez.
- Veri seti yalnızca 9 özgün öznitelik içerir; 15–20 öznitelik koşulu için öğretim üyesi onayı ayrıca belgelenmelidir.
- carat, x, y ve z arasındaki yüksek korelasyon nedeniyle katsayılar ve önem değerleri bu değişkenler arasında paylaşılır.
- y veya z değeri 30 mm ve üzerinde olan 3 olağan dışı kayıt ortak kural gereği korunmuştur; bu kayıtlar doğrusal log modellerini bozmaktadır.
- Hiperparametre arama uzayı küçük tutulmuştur ve CV skorları, ayarlar aynı katlarda seçildiği için bir miktar iyimser olabilir.
- Protokol güncellenmeden önceki denemelerde eski bir test bölmesinin sonuçları incelenmiştir; bu nedenle bağımsız bir dış veri setiyle doğrulama önerilir.

## 10. Katkı beyanı
Youmna Hawaj: veri tanıtımı ve veri sözlüğü, veri kalitesi ve temizleme, keşifsel veri analizi ve görselleştirme, ortak eğitim/test bölmesi ve CV planı, ortak ön işleme pipeline'ı, Mutual Information ile öznitelik seçimi, beş modelin deneyleri, model değerlendirmesi, öznitelik önemi ve hata analizi.

## 11. Ekip tablosu için durum
Ekip raporundaki zorunlu tablo (üye, öznitelik seçim yolu, model, her ölçüt için CV ortalama ± ss ve test), diğer üyenin sonuçları aynı ortak bölme, aynı CV katları ve aynı dört ölçütle üretildikten sonra tamamlanacaktır.

## Kaynaklar
[1] S. Agrawal, "Diamonds," Kaggle. [Çevrimiçi]. Erişim adresi: https://www.kaggle.com/datasets/shivam2503/diamonds (erişim tarihi: 18 Aralık 2026).

[2] H. Wickham, *ggplot2: Elegant Graphics for Data Analysis*, 2. baskı. New York, NY, ABD: Springer, 2016.

[3] H. Wickham, "[R] diamonds data set from ggplot2," R-help e-posta listesi, 25 Nisan 2023. [Çevrimiçi]. Erişim adresi: https://stat.ethz.ch/pipermail/r-help/2023-April/477276.html (erişim tarihi: 18 Aralık 2026).

[4] F. Pedregosa vd., "Scikit-learn: Machine learning in Python," *Journal of Machine Learning Research*, c. 12, ss. 2825–2830, 2011.
