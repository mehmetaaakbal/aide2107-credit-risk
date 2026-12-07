# Veri profili — Credit Risk Dataset

- Satır: 32581
- Sütun: 12
- Tekrar eden satır: 165

## Sütun tipleri

|                            | tip     |
|:---------------------------|:--------|
| person_age                 | int64   |
| person_income              | int64   |
| person_home_ownership      | str     |
| person_emp_length          | float64 |
| loan_intent                | str     |
| loan_grade                 | str     |
| loan_amnt                  | int64   |
| loan_int_rate              | float64 |
| loan_status                | int64   |
| loan_percent_income        | float64 |
| cb_person_default_on_file  | str     |
| cb_person_cred_hist_length | int64   |

## Eksik değerler

|                            |   eksik_sayi |   eksik_yuzde |
|:---------------------------|-------------:|--------------:|
| person_age                 |            0 |          0    |
| person_income              |            0 |          0    |
| person_home_ownership      |            0 |          0    |
| person_emp_length          |          895 |          2.75 |
| loan_intent                |            0 |          0    |
| loan_grade                 |            0 |          0    |
| loan_amnt                  |            0 |          0    |
| loan_int_rate              |         3116 |          9.56 |
| loan_status                |            0 |          0    |
| loan_percent_income        |            0 |          0    |
| cb_person_default_on_file  |            0 |          0    |
| cb_person_cred_hist_length |            0 |          0    |

## Sayısal özet

|                            |   count |     mean |      std |     min |      25% |      50% |      75% |       max |
|:---------------------------|--------:|---------:|---------:|--------:|---------:|---------:|---------:|----------:|
| person_age                 |   32581 |    27.73 |     6.35 |   20    |    23    |    26    |    30    |   144     |
| person_income              |   32581 | 66074.9  | 61983.1  | 4000    | 38500    | 55000    | 79200    |     6e+06 |
| person_emp_length          |   31686 |     4.79 |     4.14 |    0    |     2    |     4    |     7    |   123     |
| loan_amnt                  |   32581 |  9589.37 |  6322.09 |  500    |  5000    |  8000    | 12200    | 35000     |
| loan_int_rate              |   29465 |    11.01 |     3.24 |    5.42 |     7.9  |    10.99 |    13.47 |    23.22  |
| loan_status                |   32581 |     0.22 |     0.41 |    0    |     0    |     0    |     0    |     1     |
| loan_percent_income        |   32581 |     0.17 |     0.11 |    0    |     0.09 |     0.15 |     0.23 |     0.83  |
| cb_person_cred_hist_length |   32581 |     5.8  |     4.06 |    2    |     3    |     4    |     8    |    30     |
