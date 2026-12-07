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
| Orijinal (Task 3) |      0.935 |       0.971 |    0.723 | 0.829 |     0.935 |
| Anonim (k>=5)     |      0.923 |       0.933 |    0.698 | 0.798 |     0.919 |

## person_age çıkarılınca

| model                |   accuracy |   precision |   recall |    f1 |   roc_auc |
|:---------------------|-----------:|------------:|---------:|------:|----------:|
| Orijinal (yaş var)   |      0.935 |       0.971 |    0.724 | 0.829 |     0.935 |
| person_age çıkarıldı |      0.937 |       0.978 |    0.728 | 0.835 |     0.932 |

### Yaşsız modelde yaş gruplarına göre performans

|       |    n |   gercek_odememe_orani |   tahmin_odemez_orani |   recall_TPR |   FPR |   precision |    f1 |   roc_auc |
|:------|-----:|-----------------------:|----------------------:|-------------:|------:|------------:|------:|----------:|
| 18-24 | 2380 |                  0.228 |                 0.173 |        0.745 | 0.004 |       0.981 | 0.847 |     0.939 |
| 25-34 | 3238 |                  0.219 |                 0.159 |        0.707 | 0.005 |       0.977 | 0.82  |     0.926 |
| 35+   |  864 |                  0.192 |                 0.149 |        0.759 | 0.004 |       0.977 | 0.854 |     0.942 |
