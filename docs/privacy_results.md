# Gizlilik ve veri minimizasyonu sonuçları

## k-anonimlik

| seviye                        |   k (en kucuk grup) |   tek_basina_satir (k=1) |   tek_basina_yuzde |   grubu_5ten_kucuk_satir |
|:------------------------------|--------------------:|-------------------------:|-------------------:|-------------------------:|
| 0. Ham değerler               |                   1 |                    16735 |              51.64 |                    28460 |
| 1. Genelleştirme seviye 1     |                   1 |                      134 |               0.41 |                      681 |
| 2. Genelleştirme seviye 2     |                   1 |                       19 |               0.06 |                       82 |
| 3. Seviye 2 + bastırma (k>=5) |                   5 |                        0 |               0    |                        0 |

## Anonimleştirmenin modele etkisi

| model             |   accuracy |   precision |   recall |    f1 |   roc_auc |
|:------------------|-----------:|------------:|---------:|------:|----------:|
| Orijinal (Task 3) |      0.937 |       0.978 |    0.728 | 0.835 |     0.932 |
| Anonim (k>=5)     |      0.923 |       0.94  |    0.695 | 0.799 |     0.914 |

## person_age ana modelde yok — yaş eklenince ne değişir?

| model              |   accuracy |   precision |   recall |    f1 |   roc_auc |
|:-------------------|-----------:|------------:|---------:|------:|----------:|
| Ana model (yaşsız) |      0.937 |       0.978 |    0.728 | 0.835 |     0.932 |
| person_age eklendi |      0.936 |       0.97  |    0.728 | 0.832 |     0.935 |

### Yaş eklenmiş modelde yaş gruplarına göre performans

|       |    n |   gercek_odememe_orani |   tahmin_odemez_orani |   recall_TPR |   FPR |   precision |    f1 |   roc_auc |
|:------|-----:|-----------------------:|----------------------:|-------------:|------:|------------:|------:|----------:|
| 18-24 | 2380 |                  0.228 |                 0.177 |        0.756 | 0.006 |       0.974 | 0.852 |     0.946 |
| 25-34 | 3238 |                  0.219 |                 0.158 |        0.7   | 0.006 |       0.971 | 0.813 |     0.925 |
| 35+   |  864 |                  0.192 |                 0.153 |        0.759 | 0.009 |       0.955 | 0.846 |     0.947 |
