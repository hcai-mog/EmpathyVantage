# Analysis code

Code for *Helping Clinicians Empathize or Empathizing for Them? Testing Clinician-AI Divisions of Labour in Patient Message Replies* (CHI '27), by Reza H. Mogavi, Pelin Tanberg, Emily Zohar, Leif D. Anderson and Michael Inzlicht.

The notebooks are saved with their output, so you can follow every step and see every result without running anything. The participant-level data are not included, out of care for the people who took part. The section on data below explains why, and how to request access.

## The notebooks

| Notebook | What it covers |
|---|---|
| `Study1_Analysis.ipynb` | The clinicians' surveys. Tables 1 and 2, S6 to S9, S11, S13; Figures 5, S3, S4 |
| `Study2_Analysis.ipynb` | The readers' ratings. Table 3, S16 to S19, S21 to S24; Figures 6, S6 |
| `Rewrite_Logs_and_Roles.ipynb` | How often clinicians asked for a rewrite, and results by role. Tables S10, S12, S14 |

Table and figure numbers with an S are in the supplementary materials.

## The other files

| | |
|---|---|
| `results/` | the numbers behind the tables |
| `figures/` | the figures the notebooks draw |
| `data/README.md` | what each data file looks like |

## About the data

We would like this work to be as open as possible, and we have shared everything we can: the full analysis code, its output, and the summary numbers behind the tables.

The participant-level data are different. They come from clinicians who wrote replies and told us about their experience, and from people living with chronic pain. Given the sensitivity of the research and the vulnerability of the people involved, the ethics protocol approved by the University of Toronto Research Ethics Board (No. 50716) and the terms of informed consent allow us to share publicly only information from which participants cannot be identified.

De-identified data from both studies are stored securely at the University of Toronto. Researchers who would like to verify our results or build on them are welcome to get in touch. Access requires additional Research Ethics Board approval, and we are happy to explain what that involves. Please write to Reza H. Mogavi at reza.mogavi@utoronto.ca.

Questions about the code are welcome too. Thank you for your understanding, and for your interest in this work.

## Running the notebooks

With the data files in the `data/` folder:

    pip install -r requirements.txt
    jupyter notebook

Open each notebook and choose *Restart & Run All*. The order doesn't matter. Study 2 takes a few minutes, the others seconds. The notebooks write their numbers to `results/` and their figures to `figures/`.

Last run with Python 3.13, numpy 2.5.3, pandas 3.0.5, scipy 1.18.1 and matplotlib 3.11.2.

## Not reproducible from this code

The audit of the 173 rewrites (Table S15) was coded by hand. The themes in Section 4.2 come from reading the comments.

## Preregistrations

- Study 1: https://osf.io/wdcs3
- Study 2: https://aspredicted.org/kt5g2a.pdf
