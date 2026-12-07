# Model card — Kredi ödememe tahmini (Random Forest)

> Mitchell ve ark. (2019) "Model Cards for Model Reporting" yapısına göre kısa sürüm. Classroom'daki şablonun başlıkları farklıysa içerik oraya taşınabilir.

## Model bilgisi
- **Tür:** `RandomForestClassifier` (scikit-learn), 300 ağaç, `random_state=42`
- **Ön işleme (aynı Pipeline içinde):** Sayısal sütunlarda eksikler train medyanıyla dolduruluyor, kategorik sütunlara one-hot encoding uygulanıyor
- **Girdi:** 10 sütun. `person_age` (hassas sütun) ve `age_group` modele **girmiyor**; `age_group` sadece fairness ölçümü için tutuluyor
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
| **Random Forest** | **0,937** | **0,978** | **0,728** | **0,835** | **0,932** |

- Confusion matrix: 1.032 doğru "ödemez", 5.041 doğru "öder", **386 kaçırılan ödemeyen (FN)**, 23 haksız "ödemez" (FP).
- Model "öder" demeye yatkın: neredeyse hiç haksız yere ret vermiyor, ama ödemeyenlerin %27'sini kaçırıyor (tahmin edilen ödememe oranı %16,3, gerçek oran %21,9).

## Açıklanabilirlik
- En önemli özellikler (permutation importance, F1 düşüşü): `loan_percent_income` 0,265, `person_home_ownership` 0,183, `loan_grade` 0,156, `loan_intent` 0,112, `person_income` 0,105
- SHAP özetinde de ilk sıralar aynı özellikler; `person_income` SHAP'ta 2. sırada (gelir bilgisi `loan_percent_income` ile örtüştüğü için permutation'da düşük görünüyor)
- `cb_person_default_on_file` önemi neredeyse sıfır; bu bilgi büyük ihtimalle `loan_grade` içinde zaten var
- Ayrıntı: `notebooks/04_explain.ipynb`, `docs/feature_importance.md`, `docs/xai_cases.md`

## Fairness (yaş grupları, test seti)

| Grup | n | Recall | FPR | F1 |
|---|---|---|---|---|
| 18-24 | 2.380 | 0,745 | 0,004 | 0,847 |
| 25-34 | 3.238 | 0,707 | 0,005 | 0,820 |
| 35+ | 864 | 0,759 | 0,004 | 0,854 |

- Recall farkı 0,052: 25-34 yaş grubunda ödemeyenlerin daha büyük kısmı kaçırılıyor.
- FPR farkı yok denecek kadar az (0,001). Haksız ret oranı gruplar arasında eşit.
- 35+ grubu küçük (864 kişi); bu gruptaki sonuçlar daha belirsiz.

## Etik ve gizlilik
- **Veri minimizasyonu:** `person_age` ana modelden **çıkarıldı**. Kanıt (Task 5): yaş geri eklenince F1 0,835 → 0,832, recall aynı (0,728), yaş grupları arası recall farkı 0,052 → 0,059, ve 35+ grubunda FPR 0,004 → 0,009 (iki katı). Yaş başarıya katkı sağlamıyor, adaleti bozuyor; KVKK'daki ölçülülük ilkesine uygun olarak kullanılmadı.
- **Anonimleştirme:** Yaş, gelir ve çalışma süresi aralıklara çevrilip 82 satır (%0,25) çıkarılınca k ≥ 5 sağlanıyor. Bu veriyle eğitilen modelde F1 0,835 → 0,799 (−0,036), ROC-AUC 0,932 → 0,914.
- **Dolaylı bilgi:** Yaş modelde olmasa bile çalışma süresi ve kredi geçmişi uzunluğu yaşla ilişkili. Model yaşı dolaylı yoldan "görebilir".

## Sınırlılıklar ve öneriler
- Verinin toplama yöntemi, dönemi ve ülkesi bilinmiyor. Sonuçlar başka bir kitleye genellenemez.
- `loan_grade` muhtemelen kredi kurumunun kendi risk notu. Model kısmen başka bir modelin kararını öğreniyor olabilir.
- SHAP ve permutation importance ilişki gösterir, neden-sonuç göstermez.
- Recall'u artırmak için `class_weight="balanced"` veya daha düşük bir karar eşiği denenebilir. Bu, haksız ret (FP) sayısını artırır; bu denge bilinçli seçilmeli.
