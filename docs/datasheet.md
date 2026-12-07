# Datasheet — Credit Risk Dataset

> Gebru ve ark. (2021) "Datasheets for Datasets" yapısına göre kısa sürüm. Classroom'daki şablonun başlıkları farklıysa içerik oraya taşınabilir.

## Amaç (Motivation)
- **Neden kullanıyoruz:** AIDE2107 dönem projesi. Bir kredinin ödenip ödenmeyeceğini tahmin eden uçtan uca bir pipeline kurmak.
- **Görev:** İkili sınıflandırma. Hedef `loan_status` (1 = kredi ödenmedi, 0 = ödendi).

## Kaynak ve lisans
- **Kayıt:** OpenML, veri seti id 43454 — https://www.openml.org/search?type=data&id=43454
- **Asıl kaynak:** Kaggle, `laotse/credit-risk-dataset`
- **Lisans:** CC0: Public Domain (akademik kullanıma uygun)
- **Bilinmeyenler:** Kaynak sayfalarda verinin nasıl, ne zaman ve hangi ülkede toplandığı, para birimi ve gerçek mi simüle mi olduğu açıkça yazmıyor. Sonuçlar bu belirsizlikle birlikte yorumlanmalı.

## İçerik (Composition)
- **Ham veri:** 32.581 satır, 12 sütun. Her satır bir kredi başvurusu / bir kişi.
- **Sütunlar:**

| Sütun | Açıklama | Tip |
|---|---|---|
| `person_age` | Yaş (**hassas sütun**; modele girmiyor, sadece fairness ve k-anonimlik analizinde kullanılıyor) | sayı |
| `person_income` | Yıllık gelir | sayı |
| `person_home_ownership` | Ev durumu: RENT, MORTGAGE, OWN, OTHER | kategori |
| `person_emp_length` | Çalışma süresi (yıl) | sayı |
| `loan_intent` | Kredi amacı (EDUCATION, MEDICAL, VENTURE, PERSONAL, DEBTCONSOLIDATION, HOMEIMPROVEMENT) | kategori |
| `loan_grade` | Kredi notu (A–G) | kategori |
| `loan_amnt` | Kredi tutarı | sayı |
| `loan_int_rate` | Faiz oranı (%) | sayı |
| `loan_percent_income` | Kredi tutarı / gelir | sayı |
| `cb_person_default_on_file` | Kredi bürosu kaydında geçmiş ödememe (Y/N) | kategori |
| `cb_person_cred_hist_length` | Kredi geçmişi uzunluğu (yıl) | sayı |
| `loan_status` | **Hedef**: 1 = ödenmedi, 0 = ödendi | 0/1 |

- **Hedef dağılımı:** %21,8 ödenmemiş, dengesiz veri.
- **Kitle:** Genç. Medyan yaş 26, kişilerin %75'i 30 yaş veya altında (%72'si 30'un altında). Temizlik sonrası yaş grupları: 18-24 → 12.220, 25-34 → 16.115, 35+ → 4.074 satır.
- **Doğrudan kimlik:** Yok (isim, kimlik no, adres, telefon yok).
- **Yarı-tanımlayıcılar:** yaş, gelir, ev durumu, çalışma süresi. Ham verideki satırların %51,6'sı bu dört sütunda benzersiz (k = 1).

## Ön işleme (Preprocessing)
- **Eksik değerler:** `person_emp_length` 895 (%2,75), `loan_int_rate` 3.116 (%9,56). Task 2'de doldurulmadı; Task 3'te train/test ayrımından sonra, sadece train medyanıyla dolduruldu.
- **Silinen satırlar (toplam 172):** 165 birebir tekrar, 5 imkânsız yaş (123 ve 144), 2 imkânsız çalışma süresi (123 yıl). Kalan: 32.409 satır. Ayrıntı: `docs/row_log.md`.
- **Silinmeyenler:** Yüksek gelirler (en fazla 2.039.784) imkânsız olmadığı için tutuldu.
- **Eklenen:** `age_group` (18-24, 25-34, 35+). Sadece fairness analizi için, modele girmiyor.
- **Bilinen tutarsızlık:** 387 satırda `loan_percent_income`, `loan_amnt / person_income` hesabından 0,01'den fazla farklı (en fazla 0,093). Silinmedi.

## Kullanım (Uses)
- **Uygun:** Eğitim ve araştırma; kredi riski modelleme alıştırması.
- **Uygun değil:** Gerçek kişiler hakkında kredi kararı vermek. Toplama yöntemi bilinmiyor, kitle genç ağırlıklı ve temsili olmayabilir.

## Dağıtım ve bakım
- Ham veri, ara ve son tablolar proje reposunda `data/` altında tutuluyor.
- Bakım: Dönem projesi süresince proje ekibi. Kaynak veri güncellenirse profil (Task 1) yeniden çalıştırılmalı.
