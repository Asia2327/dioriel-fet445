# Dioriel - Assia Abo Shar (Üye B)

Elmas fiyat tahmini (regresyon), FET445 Veri Madenciliği. Hedef: price (USD).

## Çalıştırma
1. `diamonds.csv` dosyasını bu klasöre yerleştirin; `../00_Shared/Dioriel_Split_Plan.csv` ekibin ortak bölme dosyasıdır.
2. `pip install -r requirements.txt` (Python 3.13.18). Satır özetlerinin (hash) eşleşmesi için pandas ve scikit-learn sürümleri korunmalıdır.
3. Colab'da Drive bağlanır; yerel ortamda not defteri bu klasörden çalıştırılır veya `DIORIEL_B_BASE_DIR` ayarlanır.
4. Not defteri B00'dan B23'e sırayla çalıştırılır. B19 (test) yalnızca B14'te öznitelik seçim yöntemi belirlendikten sonra çalışır.

## Protokol
random_state=42; ortak temizleme; ortak eğitim/test bölmesi ve 5 CV katı (00_Shared); ölçütler MAE (birincil), RMSE, R², MAPE.
Modeller: DummyRegressor; Decision Tree, k-NN (temel); Random Forest, Extra Trees (topluluk).
Ortak referans: tüm öznitelikler. Bireysel seçim yolu: EMBEDDED (CV katlarının içinde).
