# Model card — Kredi ödememe tahmini (Random Forest)

> Mitchell ve ark. (2019) "Model Cards for Model Reporting" yapısına göre kısa sürüm. Classroom'daki şablonun başlıkları farklıysa içerik oraya taşınabilir.

## Model bilgisi
- **Tür:** `RandomForestClassifier` (scikit-learn), 300 ağaç, `random_state=42`
- **Ön işleme (aynı Pipeline içinde):** Sayısal sütunlarda eksikler train medyanıyla dolduruluyor, kategorik sütunlara one-hot encoding uygulanıyor
- **Girdi:** 11 sütun (`age_group` hariç tüm özellikler, `person_age` dahil)
- **Çıktı:** Kredinin ödenmeme olasılığı ve 0/1 tahmin (eşik 0,5)
- **Kod:** `notebooks/03_model.ipynb`

## Kullanım amacı
- **Amaç:** Ders projesi. Kredi riski için uçtan uca bir pipeline göstermek.
- **Kapsam dışı:** Gerçek kredi başvurularında otomatik karar. En fazla insan kararına destek olabilir.

## Eğitim ve test verisi
- Credit Risk Dataset (bkz. `docs/datasheet.md`), temizlik sonrası 32.409 satır
- %80 train (25.927), %20 test (6.482), hedefe göre `stratify`. Her iki sette ödenmeme oranı 0,219.

## Sonuçlar (test seti)

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Baseline (hep "ödendi") | 0,781 | 0 | 0 | 0 | 0,500 |
| Decision Tree (max_depth=6) | 0,921 | 0,934 | 0,687 | 0,792 | 0,884 |
| **Random Forest** | **0,935** | **0,971** | **0,724** | **0,829** | **0,935** |

- Confusion matrix: 1.026 doğru "ödemez", 5.033 doğru "öder", **392 kaçırılan ödemeyen (FN)**, 31 haksız "ödemez" (FP).
- Model çok temkinli: neredeyse hiç haksız yere ret vermiyor, ama ödemeyenlerin %28'ini kaçırıyor.

## Açıklanabilirlik
- En önemli özellikler (permutation importance, F1 düşüşü): `loan_percent_income` 0,261, `person_home_ownership` 0,177, `loan_grade` 0,151, `loan_intent` 0,111, `person_income` 0,096
- `person_age` önemi neredeyse sıfır (0,003)
- Ayrıntı: `notebooks/04_explain.ipynb`, `docs/feature_importance.md`, `docs/xai_cases.md`

## Fairness (yaş grupları, test seti)

| Grup | n | Recall | FPR | F1 |
|---|---|---|---|---|
| 18-24 | 2.380 | 0,756 | 0,007 | 0,851 |
| 25-34 | 3.238 | 0,692 | 0,006 | 0,808 |
| 35+ | 864 | 0,753 | 0,006 | 0,847 |

- Recall farkı 0,064: 25-34 yaş grubunda ödemeyenlerin daha büyük kısmı kaçırılıyor.
- FPR farkı yok denecek kadar az (0,001). Haksız ret oranı gruplar arasında eşit.
- 35+ grubu küçük (864 kişi); bu gruptaki sonuçlar daha belirsiz.

## Etik ve gizlilik
- **Veri minimizasyonu:** `person_age` çıkarılınca F1 0,829 → 0,835, recall farkı 0,064 → 0,052. Yaş modele katkı sağlamıyor. KVKK'daki ölçülülük ilkesine göre bu sütunun çıkarılması önerilir.
- **Anonimleştirme:** Yaş, gelir ve çalışma süresi aralıklara çevrilip 82 satır (%0,25) çıkarılınca k ≥ 5 sağlanıyor. Bu durumda F1 0,829 → 0,798 (−0,031).
- **Dolaylı bilgi:** Yaş çıkarılsa bile çalışma süresi ve kredi geçmişi uzunluğu yaşla ilişkili. Model yaşı dolaylı yoldan "görebilir".

## Sınırlılıklar ve öneriler
- Verinin toplama yöntemi, dönemi ve ülkesi bilinmiyor. Sonuçlar başka bir kitleye genellenemez.
- `loan_grade` muhtemelen kredi kurumunun kendi risk notu. Model kısmen başka bir modelin kararını öğreniyor olabilir.
- SHAP ve permutation importance ilişki gösterir, neden-sonuç göstermez.
- Recall'u artırmak için `class_weight="balanced"` veya daha düşük bir karar eşiği denenebilir. Bu, haksız ret (FP) sayısını artırır; bu denge bilinçli seçilmeli.
