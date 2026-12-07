| secim                 | ozellik             |   shap | etki              |
|:----------------------|:--------------------|-------:|:------------------|
| A - Doğru ödemez (TP) | loan_grade_D        |  0.162 | ödemez yönüne (+) |
| A - Doğru ödemez (TP) | loan_int_rate       |  0.106 | ödemez yönüne (+) |
| A - Doğru ödemez (TP) | person_income       |  0.1   | ödemez yönüne (+) |
| B - Doğru öder (TN)   | loan_percent_income | -0.045 | öder yönüne (-)   |
| B - Doğru öder (TN)   | person_income       | -0.037 | öder yönüne (-)   |
| B - Doğru öder (TN)   | loan_intent_VENTURE | -0.035 | öder yönüne (-)   |
| C - YANLIŞ (FN)       | loan_percent_income | -0.074 | öder yönüne (-)   |
| C - YANLIŞ (FN)       | loan_grade_A        | -0.066 | öder yönüne (-)   |
| C - YANLIŞ (FN)       | loan_int_rate       | -0.046 | öder yönüne (-)   |