# Yapay zekâ kullanım kaydı (prompts.md)

**Kullanılan araç:** Claude (Anthropic), claude.ai sohbet arayüzü
**Kural:** Repodaki her kod satırını iki öğrenci de açıklayabilmelidir. Aşağıdaki her kullanımda promptu, yapay zekânın verdiği çıktıyı, bizim değiştirdiğimiz kısmı ve nasıl kontrol ettiğimizi yazdık.

> **[Önceki sohbetler]** işaretli kayıtlar ayrı bir sohbette yapıldı. Prompt metinleri o sohbetlerden kopyalanıp eklenmelidir.

---

## 1. Veri seti seçimi ve Task 1 (Extract) — [Önceki sohbetler]

- **Prompt (özet):** Ödev şartlarına uyan, Classroom tablosundaki veri setlerinden farklı bir veri seti önerisi ve Task 1 notebook'u istendi.
- **Yapay zekânın çıktısı:** Credit Risk Dataset (OpenML 43454, CC0) önerisi; klasörleri oluşturan, veriyi indiren ve profil çıkaran `01_extract.ipynb`.
- **Değiştirdiğimiz:** OpenML indirmesi Colab'da **SSL sertifika hatası** verdi. Sertifika kontrolünü kapatmak yerine aynı veriyi asıl kaynağı olan Kaggle'dan `kagglehub` ile indirdik. Gözlemler bölümünü kendi çıktılarımızdan doldurduk.
- **Nasıl kontrol ettik:** Satır/sütun sayısını (32.581 × 12) ve lisansı OpenML kayıt sayfasıyla karşılaştırdık. Eksik değer ve min/max değerlerini `describe()` çıktısından tek tek okuduk.

## 2. Task 2 (Transform & Load) — [Önceki sohbetler]

- **Prompt (özet):** Kurala dayalı temizlik, satır kayıt tablosu ve en az 3 kalite kontrolü içeren Task 2 notebook'u istendi.
- **Yapay zekânın çıktısı:** `02_transform_load.ipynb`: tekrar silme, yaş 18–100, çalışma süresi ≤ yaş − 14, kredi geçmişi ≤ yaş kuralları; 5 `assert` kontrolü; `docs/row_log.md`.
- **Değiştirdiğimiz:**
  - Task 2'nin ilk hücresinde `NameError` aldık; `df = df_raw.copy()` olarak düzelttik.
  - Eksik değerleri Task 2'de doldurmama kararı aldık: medyanla doldurma veriden öğrenen bir adım, train/test ayrımından sonra yapılmalı.
  - "Tipleri düzelt" başlığını "Tipleri kontrol et" yaptık, çünkü Task 1'de tip sorunu bulunmadı.
  - Yüksek gelirleri silmedik (imkânsız değiller, ağaç modelleri uç değerlerden az etkilenir).
- **Nasıl kontrol ettik:** `assert` hücresinin hatasız geçtiğini gördük. Satır kayıt tablosundaki sayıları (32.581 → 32.409) her adımın `print` çıktısıyla karşılaştırdık.

## 3. Task 3 (Model)

- **Prompt:** "Bu benim projemle alakalı şu an bilmen gerekenler, arkadaşla ikimiz yapıyoruz. Şimdi Task 3'ten devam edelim." (proje özeti, ödev PDF'i ve Task 1–2 notebook'ları eklendi)
- **Yapay zekânın çıktısı:** `03_model.ipynb`: `stratify` ile train/test ayrımı, `SimpleImputer(median)` + `OneHotEncoder` içeren `Pipeline`, `DummyClassifier` baseline, Decision Tree ve Random Forest, F1/recall ile karşılaştırma, confusion matrix, sızıntı kontrolü.
- **Değiştirdiğimiz:** 12. bölümdeki rapor notlarını kendi Colab çıktılarımıza göre doldurduk. Daha sonra `person_age`'i modelden çıkardık (bkz. kayıt 8).
- **Nasıl kontrol ettik:**
  - Claude kodu önce aynı sütunlara sahip **sahte veriyle** baştan sona çalıştırıp hata vermediğini gösterdi.
  - Pipeline'daki imputer'ın öğrendiği medyanın train medyanına eşit olduğunu `assert` ile kontrol ettik (sızıntı yok).
  - Baseline'ın accuracy'sinin hedef dağılımıyla (%78) tutarlı olduğunu ve F1'inin 0 çıktığını gördük.

## 4. Task 4 (XAI)

- **Prompt:** "Bir sorun yoksa Task 4'e geçelim."
- **Yapay zekânın çıktısı:** `04_explain.ipynb`: test setinde permutation importance (F1 ile), SHAP özet grafiği, en emin doğru "ödemez", en emin doğru "öder" ve en emin şekilde yanlış (FN) tahminin SHAP waterfall açıklamaları, yorum şablonu.
- **Değiştirdiğimiz / düzeltilen:** İlk sürümde tahminler `olasılık >= 0.5` ile hesaplanıyordu; TP sayısı confusion matrix'ten 1 fazla çıktı (olasılığı tam 0,5 olan bir satır). `model.predict` kullanılacak şekilde düzeltildi; sayılar Task 3 ile eşleşti (TP 1.026, FN 392).
- **Nasıl kontrol ettik:** TP/TN/FN sayılarını Task 3'teki confusion matrix ile karşılaştırdık. Üç seçilen kişinin ham değerlerine bakıp SHAP açıklamasının mantıklı olup olmadığını tartıştık (ör. C kişisinde kredi gelirin sadece %8'i ve not A).

## 5. Notebook'ların çalıştırılması

- **Prompt:** "Bu çalıştırma kısımlarını da sen yapamaz mısın?"
- **Yapay zekânın çıktısı:** Claude notebook'ları kendi ortamında çalıştırdı. Kaggle ve OpenML o ortamdan engelli olduğu için verinin **GitHub'daki herkese açık bir kopyasını** kullandı.
- **Nasıl kontrol ettik:** Kopyanın aynı veri olduğu Task 1 bulgularıyla doğrulandı: 32.581 satır, eksik 895 / 3.116, yaş en fazla 144, çalışma süresi en fazla 123, gelir en fazla 6.000.000, ödenmeme oranı %21,8, medyan yaş 26. Notebook'ları kendi Colab'ımızda, Kaggle'dan indirilen veriyle ve Google Drive üzerinden yeniden çalıştırdık. Task 1–2 sayıları birebir aynı çıktı (32.581 satır, eksik 895 / 3.116, 165 tekrar, temizlik sonrası 32.409). Baseline ve Decision Tree sonuçları da birebir aynı (F1 0 ve 0,792). Random Forest sonuçları yaşı çıkarma kararı nedeniyle değişti (kayıt 8). `03_model` notebook'unu bir kez daha çalıştırdık, sonuçlar aynı kaldı (`random_state=42`).

## 6. Task 5 (Etik, gizlilik, güvenlik) ve belgeler

- **Prompt:** "Task 5 de bitsin, sonra GitHub vs ayarlarız."
- **Yapay zekânın çıktısı:** `05_ethics.ipynb` (yaş gruplarına göre fairness, k-anonimlik, genelleştirme + bastırma ve modele etkisi, `person_age` çıkarılınca model); `docs/threat_map.md`, `docs/datasheet.md`, `docs/model_card.md`.
- **Değiştirdiğimiz / düzeltilen:**
  - Datasheet'teki "%75'i 30 yaş altı" ifadesi veriyle kontrol edilince yanlış çıktı: %75'i 30 yaş **veya altında**, 30'un altında olanlar %72. Düzeltildi.
  - [Doldurun: Classroom şablonuna göre yaptığınız değişiklikler]
- **Nasıl kontrol ettik:** Belgelerdeki tüm sayılar notebook çıktılarıyla (`docs/fairness.md`, `docs/k_anonymity.md`, `docs/privacy_results.md`) karşılaştırıldı. Kategori listeleri ve yaş grubu sayıları veriden yeniden hesaplandı.

## 7. README, prompts.md ve rapor taslağı

- **Prompt:** "Şimdi ben sana GitHub erişimine izin vereyim, diğer işleri hallet."
- **Yapay zekânın çıktısı:** README, bu dosyanın taslağı, görev görev ayrılmış git commit'leri ve İngilizce 2 sayfalık rapor (Claude Docs'ta; PDF/Word olarak indirilebilir).
- **Değiştirdiğimiz:** Rapor dilini İngilizce seçtik. [Doldurun: rapor ve katkı beyanında yaptığınız değişiklikler]
- **Nasıl kontrol ettik:**
  - Raporun ilk sürümü PDF'e aktarılınca 3 sayfadan uzun çıktı; yazı küçültülmeden metin kısaltıldı ve 2 sayfaya indirildi (katkı beyanı hariç).
  - Rapordaki sayılar `docs/` tablolarıyla karşılaştırıldı. [Doldurun: kendi kontrolünüz]

## 8. `person_age`'i ana modelden çıkarma kararı

- **Prompt (özet):** "Rapor şu an yaşın çıkarılmasını öneriyor; çıkarıp çıkarmayacağımıza karar vermemiz gerekiyor." Claude iki seçenek sundu: (A) notebook'lar aynen kalır, rapor öneride bulunur; (B) yaş ana modelden çıkarılır, 3–5 yeniden çalıştırılır.
- **Seçimimiz:** B. Kanıt zaten elimizdeydi (önem ≈ 0,003, yaşsız model eşit derecede iyi). "Bulguya göre davrandık" demek, sadece "öneriyoruz" demekten daha tutarlı.
- **Yapay zekânın çıktısı:**
  - `03_model`: `SENSITIVE_DROPPED = ["person_age"]`; model 11 yerine 10 özellikle eğitiliyor. Gerekçe 1. bölüme yazıldı.
  - `05_ethics`: karşılaştırmanın yönü çevrildi (ana model yaşsız ↔ yaş eklenmiş model); anonim modelden `age_group` özelliği çıkarıldı (yaş arka kapıdan geri girmesin diye); `docs/figures` klasörü oluşturma satırı eklendi.
  - `04_explain`: yaşın vekil değişkenler (kredi geçmişi, çalışma süresi) üzerinden dolaylı etkisi sınırlılıklara eklendi.
- **Değiştirdiğimiz:** Task 4 ve Task 5 yorumlarını yeni çıktılara göre yazdık; SHAP özet grafiğini permutation importance ile karşılaştırdık.
- **Nasıl kontrol ettik:**
  - Claude kodu önce sahte veriyle çalıştırıp hata vermediğini gösterdi; sonra biz Colab'da 1 → 5 sırasıyla çalıştırdık.
  - `docs/` tablolarının notebook çıktılarıyla birebir aynı olduğunu karşılaştırdık.
  - Sonuç: yaşsız model F1 0,835 (yaşlı 0,832), yaş grupları arası recall farkı 0,052 (yaşlı 0,059). Yaş eklenince 35+ grubunda FPR 0,004'ten 0,009'a çıkıyor, yani karar doğrulandı.

## 9. Teslim öncesi kontrol ve repo güncellemesi

- **Prompt:** "Şimdiye kadar yaptıklarımızı gözden geçir, eksik veya çalışmayan bir şey varsa haber et." (Claude'a Google Drive'daki proje klasörü ve GitHub reposu okuma erişimiyle gösterildi.)
- **Yapay zekânın bulguları:**
  - Repodaki notebook'lar, tablolar, README ve model card hâlâ yaşlı modelin sonuçlarını gösteriyordu.
  - `03_model` Drive'da çıktısız kaydedilmişti.
  - `05_ethics`'te eski kalmış bir cümle ("Orijinal model: yaş, gelir…") ve eksik Task 5 yorumu vardı; `04_explain`'de bir biçim hatası vardı.
- **Değiştirdiğimiz:** `03_model`'i Colab'da yeniden çalıştırıp kaydettik. Notebook'ları, tabloları ve grafikleri Drive'daki son hâlleriyle değiştirdik; README, model card, threat map ve datasheet'i yeni sayılarla güncelledik.
- **Nasıl kontrol ettik:** README, model card ve threat map'teki her sayıyı `docs/model_results.md`, `docs/fairness.md` ve `docs/privacy_results.md` ile karşılaştırdık.
