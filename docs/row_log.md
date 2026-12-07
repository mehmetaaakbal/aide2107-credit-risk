| adim                       |   satir_sayisi |   silinen | neden                              |
|:---------------------------|---------------:|----------:|:-----------------------------------|
| 0. Ham veri                |          32581 |         0 | -                                  |
| 1. Tekrarlar silindi       |          32416 |       165 | Birebir aynı satırlar              |
| 2. İmkânsız yaş            |          32411 |         5 | Yaş 18-100 aralığı dışında         |
| 3. İmkânsız çalışma süresi |          32409 |         2 | Çalışma süresi > yaş - 14          |
| 4. İmkânsız kredi geçmişi  |          32409 |         0 | Kredi geçmişi > yaş                |
| 5. Curated                 |          32409 |         0 | Satır silinmedi, age_group eklendi |