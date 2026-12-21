# Before publishing (this file is in .gitignore and won't be uploaded)

**This folder is the one to upload.** It contains both language versions. The two earlier folders (`ml-coursework` for French, `ml-coursework-en` for English) were intermediate copies; you can keep them as backups or delete them once this one is on GitHub.

Each answer exists twice, in `en/` and `fr/`. Tip: write each answer in one language, then translate it into the other, or ask Claude to translate it, so both versions say the same thing.

## 1. Confirm
- [x] The exercises are yours, done individually or in a group (confirmed 21 Dec 2026). The README says some were group work.
- [ ] Optional: credit the classmates you worked with by name in the README, after asking them.
- [ ] Your instructor agrees that exercise solutions can be published, including in translation.
- [ ] The course-made data files (`I_U.csv`, `dataset.csv`, `data_RP.csv`) may be shared. If not, remove notebooks 01 and 03 (in both folders) or replace their data.

## 2. Write or rewrite the answers (in both `en/` and `fr/`)
Your existing answers were kept, and translated into English as written. The ones listed here are missing, or no longer match the corrected results.

**01 – simple linear regression**
- [ ] Q5, justify the model choice: the points form a straight line, and the correlation is −0.99.
- [ ] Q12, definitions of R², MSE, RMSE, MAE and MAPE, then a comment on accuracy: R² = 0.973, RMSE = 1.22. MAPE is computed without the point I = 0.
- [ ] Q17: the current answer (errors already calculated) misses the point. The usual answer is to keep part of the data aside (a test set or cross-validation) and measure the error on it.
- [ ] Q21/Q22, comment on the tables. With 20 % training data, the test R² is 0.34 with an ordered split and 0.63 with a random split; with 80 %, 0.65 and 0.72.

**02 – multiple linear regression**
- [ ] Q4, Q5 and Q6 comments (distribution, pairplot, heatmap) are empty. Sales are most correlated with TV, then radio; newspaper is weakly correlated.
- [ ] Rewrite the two R² conclusions (81.10 % / 90.11 % "of the data fit the model"). R² is the **share of the variance of sales explained** by the model. The test R² values are 0.79 (TV only) and 0.87 (all three).

**03 – polynomial regression**
- [ ] Q13: why linear regression can fit a polynomial (the model is linear in its coefficients).
- [ ] Q14: compare degrees 1, 2 and 15 (code + comment). The last cell is still empty.

**04 – KNN vs SVC**
- [ ] Rewrite the comment after the k curve ("around 1 up to K = 60, then close to 0"). The actual results are 0.96 → 0.91 up to k = 61, then 0.65 and 0.61.
- [ ] Rewrite the SVC conclusion ("SVC lower than KNN for K < 60"). The actual results are SVC 0.93 against KNN 0.91–0.96.
- [ ] Optional: answer the comment for Q8.

**05 – cross-validation**
- [ ] Remark after Q5: change 0.455 / $45,500 to **0.450 / $45,000**.
- [ ] Rewrite the final comment ("very close… mean MAE is 0.6"). The actual cross-validated MAE is **0.460 ± 0.014**, and the plots use cross-validated predictions.

**06 – SVM tuning**
- [ ] Nothing missing.

## 3. Publish
- [ ] Rerun every notebook in both folders after writing the answers (Kernel → Restart & Run All).
- [ ] Before uploading, search the folder for "mhass" to make sure no path has come back.
- [ ] Create the GitHub repository (e.g. `machine-learning-exercises`) and upload this folder.
- [ ] Add the link to your CVs and LinkedIn. For English applications, you can link directly to the `en/` folder.
