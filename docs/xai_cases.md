| secim                 | ozellik                    |   shap | etki              |
|:----------------------|:---------------------------|-------:|:------------------|
| A - Doğru ödemez (TP) | loan_percent_income        |  0.375 | ödemez yönüne (+) |
| A - Doğru ödemez (TP) | person_income              |  0.298 | ödemez yönüne (+) |
| A - Doğru ödemez (TP) | person_home_ownership_RENT |  0.055 | ödemez yönüne (+) |
| B - Doğru öder (TN)   | loan_percent_income        | -0.063 | öder yönüne (-)   |
| B - Doğru öder (TN)   | loan_grade_A               | -0.06  | öder yönüne (-)   |
| B - Doğru öder (TN)   | loan_int_rate              | -0.038 | öder yönüne (-)   |
| C - YANLIŞ (FN)       | loan_percent_income        | -0.071 | öder yönüne (-)   |
| C - YANLIŞ (FN)       | loan_grade_A               | -0.064 | öder yönüne (-)   |
| C - YANLIŞ (FN)       | loan_int_rate              | -0.045 | öder yönüne (-)   |