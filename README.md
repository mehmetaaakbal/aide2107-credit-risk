# AIDE2107 Dönem Projesi — Kredi Riski için Uçtan Uca Yapay Zekâ Pipeline'ı

**Ders:** AIDE2107 Introduction to AI, Data Engineering and Ethics — Dr. Sultan Zeybek, İstanbul Üniversitesi, 2026–2027 Güz

| Öğrenci | Numara |
|---|---|
| Mehmet Akbal | 5003240020 |
| Egemen Anıl | 5003240019 |

## Görev ve veri

- **Veri seti:** Credit Risk Dataset — kayıt: [OpenML id 43454](https://www.openml.org/search?type=data&id=43454), asıl kaynak: Kaggle `laotse/credit-risk-dataset`
- **Lisans:** CC0: Public Domain
- **Görev:** İkili sınıflandırma. Hedef `loan_status` (1 = kredi ödenmedi, 0 = ödendi)
- **Hassas sütun:** `person_age`. Veri minimizasyonu için **modele girmiyor**; fairness ölçümü için `age_group` (18-24, 25-34, 35+) ayrı tutuluyor
- **Boyut:** 32.581 satır × 12 sütun (temizlik sonrası 32.409)

## Klasör yapısı

```
data/raw/          ham veri, değiştirilmeden (credit_risk_raw.csv)
data/staging/      kurala dayalı temizlik sonrası
data/curated/      modele giren son tablo (+ age_group)
notebooks/         01–05 Colab notebook'ları
docs/              datasheet.md, model_card.md, threat_map.md, sonuç tabloları, grafikler
prompts.md         yapay zekâ kullanım kaydı
```

## Nasıl çalıştırılır

Notebook'lar Google Colab için yazıldı ve **sırayla** çalıştırılmalı (her biri bir öncekinin çıktısını kullanır):

| Sıra | Notebook | Ne yapar | Çıktı |
|---|---|---|---|
| 1 | `01_extract.ipynb` | Veriyi Kaggle'dan indirir, profil çıkarır | `data/raw/`, `docs/data_profile.md` |
| 2 | `02_transform_load.ipynb` | Tekrarlar ve imkânsız değerleri siler, 5 kalite kontrolü | `data/staging/`, `data/curated/`, `docs/row_log.md` |
| 3 | `03_model.ipynb` | Train/test ayrımı, baseline, Decision Tree, Random Forest | `docs/model_results.md`, `models/` |
| 4 | `04_explain.ipynb` | Permutation importance, SHAP, 3 tahminin açıklaması | `docs/feature_importance.md`, `docs/xai_cases.md` |
| 5 | `05_ethics.ipynb` | Yaş gruplarına göre fairness, k-anonimlik, veri minimizasyonu | `docs/fairness.md`, `docs/k_anonymity.md`, `docs/privacy_results.md` |

- Her notebook ayrı bir Colab oturumunda çalışır; aralarındaki bağlantı Google Drive'daki ortak klasördür. Hepsi başta Drive'ı bağlar ve `MyDrive/AIDE_Project` klasöründe çalışır (01 ve 02 klasörü yoksa oluşturur).
- 02 ham veriyi `data/raw/`'dan okur; dosya yoksa Kaggle'dan yeniden indirir.
- `models/` klasörü repoda yok (`.gitignore`); `03_model.ipynb` çalışınca oluşur. 04 ve 05 bu dosyayı kullanır.
- `random_state=42` sabit, sonuçlar tekrar üretilebilir.

## Sonuçlar (test seti, 6.482 satır)

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Baseline (hep "ödendi") | 0,781 | 0 | 0 | 0 | 0,500 |
| Decision Tree (max_depth=6) | 0,921 | 0,934 | 0,687 | 0,792 | 0,884 |
| **Random Forest (300 ağaç)** | **0,937** | **0,978** | **0,728** | **0,835** | **0,932** |

- **En önemli özellikler:** kredi/gelir oranı, ev durumu, kredi notu, kredi amacı, gelir.
- **Fairness:** Haksız ret oranı (FPR) gruplar arasında eşit (0,004–0,005); recall farkı 0,052 (25-34 grubu en düşük).
- **Veri minimizasyonu:** `person_age` ana modelde yok. Yaş geri eklenince F1 artmıyor (0,835 → 0,832), recall farkı büyüyor (0,052 → 0,059) ve 35+ grubunda FPR iki katına çıkıyor (0,004 → 0,009).
- **Gizlilik:** Ham veride k = 1 (satırların %51,6'sı benzersiz). Genelleştirme + 82 satır bastırma ile k ≥ 5; F1 0,835 → 0,799.

Ayrıntılar: `docs/model_card.md`, `docs/datasheet.md`, `docs/threat_map.md`

## Yapay zekâ kullanımı

Projede Claude (Anthropic) kullanıldı. Her önemli kullanımın promptu, çıktısı, yaptığımız değişiklikler ve kontrol yöntemi `prompts.md` dosyasında.
