# EmpathyVantage

EmpathyVantage is a research app for studying how clinicians and AI can share the work of writing empathic replies to patients. It was built for our CHI 2027 paper, *Helping Clinicians Empathize or Empathizing for Them? Testing Clinician-AI Divisions of Labour in Patient Message Replies*.

A clinician reads a message from a hypothetical patient and writes a reply. Two kinds of AI support can be switched on or off:

- **Reflect** shows six short cards about what the patient's message expresses. It does not suggest what to write.
- **Tune** rewords the clinician's own draft to adjust how it expresses empathy. It does not write a reply from scratch.

This gives the four conditions in the study:

| Condition | Reflect | Tune | Tutorial |
|---|:---:|:---:|---|
| **A** Baseline | | | [Watch (0:51)](tutorials/condition-a-baseline.mp4) |
| **B** Rewrite-only | | ✓ | [Watch (1:56)](tutorials/condition-b-rewrite-only.mp4) |
| **C** Reflect-only | ✓ | | [Watch (1:00)](tutorials/condition-c-reflect-only.mp4) |
| **D** Full system | ✓ | ✓ | [Watch (1:41)](tutorials/condition-d-full-system.mp4) |

> **EmpathyVantage is a research probe. Do not use it for real patient care, and do not enter real patient information.**

**[Try it online](https://hcai-mog.github.io/EmpathyVantage/)**: no download or API key needed. When asked for an API key, type `lumos`.

**New here?** The [slides](slides/empathyvantage-chi2027-slides.pdf) give a short overview of the study and its main results.

## Try it in five steps

You do not need to install anything or have an API key.

1. Open the [online version](https://hcai-mog.github.io/EmpathyVantage/) in a desktop browser.
2. Enter a made-up email address, such as `name@example.com`.
3. When asked for an OpenAI API key, type `lumos`. This starts test mode.
4. Tick the box and select **Begin study**.
5. Open card A. Cards B, C and D unlock after you submit A.

In test mode no AI is called. The cards and rewrites are labelled placeholders, and a **Test mode** label appears in the top bar.

To run it on your own computer instead, download this repository (**Code**, then **Download ZIP**), unzip it, and open `empathyvantage-local-annotated.html`. You still need to be online, because the page loads React, Babel and its fonts from public servers.

In test mode, what you type stays in your own browser. If you use an OpenAI key, the text needed for the cards and rewrites is also sent to OpenAI. We do not receive it in either case.

### See real AI output

Enter an OpenAI API key instead of `lumos`. The key needs access to `gpt-5.2`, and OpenAI will bill it for your use. The key is kept in your browser and sent only to OpenAI. It stays there until you use **Reset**, so revoke it when you no longer need it.

If you already started in test mode, use **Reset** first.

### Accessibility

The app can be used with a keyboard alone. Use Tab to move, Enter or Space to open a card, and Escape to close most pop-up windows. The Tune triangle itself needs a mouse or touch, but the number boxes and presets below it do the same job. The tutorial videos have on-screen captions.

## Codes used in the app

| Code | Where to enter it | What it does |
|---|---|---|
| `lumos` | OpenAI API key field at sign-in | Starts test mode |
| `RESET-CODE` | **Vignette settings** in the top bar | Opens the researcher settings: participant ID, condition order and vignette order |
| `RESET-CODE` | **Reset** in the top bar | Permanently erases the email, API key and all replies in that browser |

These codes only prevent accidental use. Anyone can read them in the page source, so they are not a security measure.

## What is in this repository

| File | Contents |
|---|---|
| `empathyvantage-local-annotated.html` | The whole app in one file, with explanatory comments |
| `tutorials/` | Four narrated and captioned tutorial videos |
| [`surveys.md`](surveys.md) | Survey questions for both studies and the disclosure labels |
| [`analysis/`](analysis/) | Analysis notebooks for both studies with saved output, summary results and figures |
| `slides/` | Overview slides of the CHI 2027 paper (PDF) |
| [`supplementary-materials.pdf`](supplementary-materials.pdf) | Supplementary materials of the CHI 2027 paper |
| `README.md` | This guide |
| `index.html` | Start page for the online version; it opens the app |
| `CITATION.cff` | Citation details, read by GitHub |
| `LICENSE` | License for the app and analysis code |

To read the code, start with the guide at the top of the HTML file. It lists where to find the vignettes, the AI prompts, the triangle control and the export format, and it matches the terms in the paper to the names in the code.

The full prompts, design history and additional analyses are in the paper's supplementary materials. Clinicians' replies and other participant-level data are not included, because the approved ethics protocol does not allow their public release. The [analysis README](analysis/README.md) explains how researchers can request access.

## How this version differs from the study

Participants used either a local version or a hosted version of the app. This release is based on the local version. The prompts, AI settings, vignettes and writing tasks are unchanged. The differences are:

- The app is titled EmpathyVantage. It was titled "Clinical Patient Messaging System".
- The surveys themselves are not part of the app. Their buttons point to [`surveys.md`](surveys.md), which lists the questions.
- The tutorial videos were made again for this release (see the table below).
- The code that opens the researcher settings and the reset button is `RESET-CODE`. It replaces the code used in the study. If you run your own study, choose a new one (search for `ACCESS_CODE` in the HTML file).
- Notes for readers, a credit to the paper and code comments were added.
- One unclosed code comment that stopped the page from loading was fixed.
- Accessibility was improved: keyboard use, labels for screen readers, text contrast, reduced motion and narrow screens.
- Unused code was removed.

### Original and new tutorial videos

The original videos were the ones offered to clinicians during the study. They could identify the authors, so they were withheld from the anonymous submission. The new videos were made for this public, camera-ready release.

| Condition | Original (used in the study) | New (this release) |
|---|:---:|:---:|
| A Baseline | 0:40 | 0:51 |
| B Rewrite-only | 2:29 | 1:56 |
| C Reflect-only | 1:07 | 1:00 |
| D Full system | 4:12 | 1:41 |
| **Total** | **8:28** | **5:28** |

Both sets explain how to use each condition. The new videos have a synthetic voice, on-screen captions and example text. The new video for D is much shorter because it covers Reflect and Tune briefly and refers to the videos for B and C for detail.

The lengths reported in the paper and its supplementary materials are those of the original videos. Please use those when interpreting the study's results.

## Adapt it for your own work

You are welcome to change the app and use it creatively. Some common starting points, all in the HTML file:

| To change | Search for |
|---|---|
| Patient messages | `VIGNETTES` |
| AI model and temperature | `OPENAI_MODEL`, `TEMPERATURE` |
| Reflect prompts | `buildCardsPrompt`, `buildRegenCardPrompt` |
| Tune prompt | `buildTransformPrompt` |
| Researcher code | `ACCESS_CODE` |
| Survey notice | `SurveyNotice` |

If you plan to run a study with it:

- Get approval from your own research ethics board.
- Set the condition and vignette order in **Vignette settings** before the participant selects **Begin study**. If you set nothing, the app assigns an order at random and does not show it.
- Export the data before using **Reset**. Reset cannot be undone.
- Remove email addresses from exported files before sharing them. They appear in more than one place, including inside `raw_session`.
- Read the "Known behaviours" list at the top of the HTML file. For example, a submitted reply can still be edited, and changing the assignment later affects the vignette label in the export.

## How to cite

If you use or adapt EmpathyVantage, please cite the paper:

> Reza H. Mogavi, Pelin Tanberg, Emily Zohar, Leif D. Anderson, and Michael Inzlicht. 2027. Helping Clinicians Empathize or Empathizing for Them? Testing Clinician-AI Divisions of Labour in Patient Message Replies. In *Proceedings of the ACM CHI Conference on Human Factors in Computing Systems (CHI '27)*. ACM, New York, NY, USA.

```bibtex
@inproceedings{mogavi2027helping,
  author    = {Mogavi, Reza H. and Tanberg, Pelin and Zohar, Emily and Anderson, Leif D. and Inzlicht, Michael},
  title     = {Helping Clinicians Empathize or Empathizing for Them? {T}esting Clinician-{AI} Divisions of Labour in Patient Message Replies},
  booktitle = {Proceedings of the ACM CHI Conference on Human Factors in Computing Systems (CHI '27)},
  year      = {2027},
  publisher = {ACM},
  address   = {New York, NY, USA}
}
```

The DOI will be added when it is available.

## License

Copyright (c) 2026 Reza H. Mogavi, Pelin Tanberg, Emily Zohar, Leif D. Anderson, and Michael Inzlicht.

- **Code (the app and the analysis notebooks):** [MIT License](LICENSE). You may use, change and share it, including commercially, as long as you keep the copyright and license notice.
- **Patient vignettes, survey questions, tutorial videos and this README:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt them, including commercially, as long as you give credit, link to the license and say what you changed.

The two sign-in illustrations (the clinician and the key) were generated with ChatGPT. We claim no copyright in them, and you may reuse them.

The paper, its supplementary materials and the slides are not covered by these licenses. If you share a modified version, please make clear that it is not the version used in our study.

## Acknowledgements

This research is based on work supported by the Canadian AI Safety Institute Research Program at CIFAR through a Catalyst Award.

We acknowledge the support of the Natural Sciences and Engineering Research Council of Canada (NSERC), funding reference number RGPIN-2024-05280.

Nous remercions le Conseil de recherches en sciences naturelles et en génie du Canada (CRSNG) de son soutien, numéro de référence RGPIN-2024-05280.

We thank the Schwartz Reisman Institute for Technology and Society at the University of Toronto for making this collaboration possible.

The four patients are hypothetical. Their messages were inspired by accounts collected by the [Health Experience Insights (HEXI)](https://hexi.ox.ac.uk/) project at the University of Oxford. No real patient's account is reproduced.

We thank the clinicians and the people living with chronic pain who took part in our studies, and the two clinicians who advised on the design.

## Contact

Reza Mogavi: [reza.mogavi@utoronto.ca](mailto:reza.mogavi@utoronto.ca) · [rezamogavi.com](https://rezamogavi.com/)
