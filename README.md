# BMM4111 Makine Öğrenmesi Dönem Ödevi: Diamonds

Aynı veri kümesi üzerinde üç problem:

| Görev | Hedef | Modeller |
|---|---|---|
| Sınıflandırma | `cut` (kesim kalitesi, 5 sınıf) | Baseline, Random Forest, ANN |
| Regresyon | `price` (dolar) | Baseline, doğrusal regresyon, Random Forest, ANN |
| Kümeleme | yok | K-Means |

## Veri kaynağı
Diamonds, OpenML 42225 (public domain): https://www.openml.org/d/42225
Defter veriyi otomatik indirir, elle dosya indirmek gerekmez.

## Çalıştırma
**Google Colab:** Dosya > Not defteri aç > GitHub sekmesinden bu depoyu seçin, `diamonds_ml.ipynb` dosyasını açın ve "Tümünü çalıştır" deyin.

**Bilgisayarda** (Python 3.12 ile denendi):
```
pip install -r requirements.txt
jupyter notebook diamonds_ml.ipynb
```
Tam çalıştırma, geliştirildiği bilgisayarda yaklaşık 5 dakika, ücretsiz Colab'de yaklaşık 15 dakika sürdü.

## Yeniden üretilebilirlik
Tüm rastgelelik `SEED = 42` ile sabittir. Defter iki ortamda denendi ve aynı sonuçları verdi: `requirements.txt` içindeki sürümler ve Colab (scikit-learn 1.6.1, pandas 2.2.3, numpy 2.4.6).
