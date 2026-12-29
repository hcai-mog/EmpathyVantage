# Data files

To protect the people who took part, the data files themselves are not in this folder. The main README explains why, and how to request access. In the meantime, this page describes each file, so that you can still follow what the code does.

## Study 1

| File | Rows | One row is |
|---|---|---|
| `condition_a_clean.csv` to `condition_d_clean.csv` | 24 each | one clinician's survey after that condition |
| `participant_metadata.csv` | 24 | one clinician: condition order, vignette order, role, experience, AI experience |
| `Iterations.csv` | 24, plus 2 summary rows | one clinician: rewrites and card regenerations per condition |

The survey columns are named after the items in Table S2 of the supplement. Answers are stored as words ("Somewhat agree") and turned into 1 to 7 in the notebook.

## Study 2

| File | Rows | One row is |
|---|---|---|
| `participants.csv` | 400 | one rater: arm, rotation, demographics, end-of-session items |
| `trials.csv` | 1,600 | one rater reading one reply, with the 13 ratings |
| `replies.csv` | 96 | one reply; `reply_id` is `{condition}-P{clinician}` |

The rating columns are named after the items in Table S3. `auth_template_R` and `eff_rushed_R` are stored as answered and reversed in the notebook. `ai_involvement` in `trials.csv` is filled only in the disclosed arm.

Conditions: A = unaided, B = rewrite-only, C = reflect-only, D = full system.
