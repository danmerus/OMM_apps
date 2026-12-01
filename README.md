# OMM apps
To run locally: `streamlit run %appname%.py`

## treatment_choice.py — ENDOCIN TACTICS (выбор тактики ведения)

The app reads only `data/treatment_choice_model.json`. To retrain on a new Excel file from the clinicians:

```
pip install streamlit scikit-learn openpyxl matplotlib
python treatment_choice_train.py "ИСХОДЫ НОВАЯ БАЗА ДАННЫХ.xlsx"
```

This rewrites `data/treatment_choice_model.json` and saves the cross-validated metrics locally in
`treatment_choice_metrics/` (`report.txt` with the classification report, `metrics.png` with the report and confusion matrix,
`feature_association.csv`); `--out-dir` picks another folder. The app shows only the recommendation.
Commit only the JSON: **never commit the Excel file, it contains surnames.**

Expected Excel layout: patients on the first two sheets (the split between them is not used by the
model); row 1 = column names; column A = surname, its fill colour = class (green = favourable
clinico-biological phenotype, red = unfavourable). Columns are matched
by name, so their order may differ between sheets; if a column is renamed in only one sheet, training
stops and lists the mismatch (add the old→new name to `ALIASES`).

How it decides: one model (logistic regression) estimates the chance of a favourable clinico-biological
phenotype from 35 inputs in five sections: anamnesis, HPV and cervical IHC, microbiota, IHC of the
endometriosis lesion removed at surgery, IHC of the endometrium. The list is fixed in `FEATURE_GROUPS`
in `treatment_choice_train.py`, agreed with the clinicians; edit it there and retrain to change the
form. At ≥ 50 % the app recommends observation, otherwise a
personalised observation model with extended monitoring. The old 21.11.2026 file lacks the
lesion IHC columns, so training on it now stops and lists them.

In the 29.11.2026 data (55 patients) p16 and Ki-67 in the cervical epithelium each separate the two
phenotypes on their own, so they carry most of the weight and the lesion IHC barely moves the result.
Without those two markers the other inputs reach leave-one-out AUC ≈ 0.73, and ≈ 0.82 with the new
lesion and endometrium IHC added.

## crio_implantation.py — PREDICT RIF Implantation

Predicts pregnancy in ART programmes for patients with repeated implantation failure (RIF), from a pipelle
biopsy of the endometrium. The formula (logistic, 6 inputs: CD138, CD34, p53, PTEN, ΔCt miR-135a-5p and
miR-143-3p) is the clinicians' own and is hardcoded in the app, with no training step. Input ranges
for the out-of-range warning come from their 20-patient database. Never commit that Excel file: it
contains full names. At P ≥ 50 % the app predicts pregnancy. ΔCt = Ct(target) − Ct(miR-16-5p): all 20 values
in the database match this when checked against the raw Ct values (not miR-29b-3p).
