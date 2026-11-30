# Picturing Children's Books

Analysis of two corpora of illustrated children's books, using crowd-annotated image data from the Zooniverse citizen science platform. We explore 3 central questions: who/what is most commonly visualized, which entities co-occur, and how visual depictions change over time in children's books.

- **HIST** (historical): Internet Archive (IA) children's books, 1730s to 1930
- **CONT** (contemporary): International Children's Digital Library (ICDL), with two sub-groups, **EN** (English) and **WORLD** (all other languages)

Authors: Keya Tyagi, Prof. Andrew Piper

The analysis lives in a single notebook, `NEW_ANALYSIS.ipynb`, which reads the three "new" tables described below.

---

## Repository layout

```
data/
    DATA_PicturingStories_Consensus_Wide.csv     # annotations, both corpora
    DATA_PicturingStories_IA_Metadata.csv        # book/image metadata, IA
    DATA_PicturingStories_ICDL_Metadata.csv      # book/image metadata, ICDL
src/
    NEW_ANALYSIS.ipynb                           # the analysis
    fighting_words_py3.py                        # Hessel's Fightin' Words code
```

The old tables (`DATA_Illustration_IA_Annotations_Consensus_Final.csv` and `DATA_Illustration_ICDL_Annotations_Consensus_Final.csv`) and old notebooks (`IA_Hist_data_exploration_notebook.ipynb`, `IA_2_ICDL.ipynb`) are kept for reference only. The new notebook does not read them.

---

## The data tables

### 1. `DATA_PicturingStories_Consensus_Wide.csv` (annotations)

One row per image *per subject_id*, 71,843 rows, 63 columns. Both corpora are in one file, separated by the `dataset` column (`IA` or `ICDL`).

**Identifiers**

| Column | Description |
|---|---|
| `dataset` | `IA` or `ICDL` |
| `subject_ids` | Annotation-platform subject ID for the image |
| `filename` | Image filename (join key to the metadata files, together with `dataset`) |
| `book_id` | Book identifier (IA item ID or ICDL book ID) |
| `caption` | Annotator-written captions for the image, joined with ` \| `. Empty for many rows. |

**Annotation columns.** Each task (T0 to T7) is stored as one 0/1 column per answer option.

| Task | Question | Columns |
|---|---|---|
| **T0** | Is this an illustration? | `T0_Yes`, `T0_No` |
| **T1** | Which characters appear? (multi-select) | `T1_Man`, `T1_Woman`, `T1_Boy`, `T1_Girl`, `T1_Animal`, `T1_Mythical`, `T1_AnimateObject`, `T1_Other`, `T1_None` |
| **T2** | Setting | `T2_Outdoors`, `T2_Indoors`, `T2_Both` (both / ambiguous) |
| **T3** | Which kinds of objects appear? (multi-select) | `T3_Nature`, `T3_Architecture`, `T3_Household`, `T3_ReadingArt`, `T3_Vehicles`, `T3_Toys`, `T3_Other`, `T3_None` |
| **T4** | Emotional intensity (1 = very calm, 5 = very intense) | `T4_Intensity`, appears to be the mean over annotators, since values such as 2.67 occur |
| **T5** | What are the characters doing? (multi-select, 21 actions) | `T5_Standing`, `T5_Looking`, `T5_Sitting`, `T5_HoldingObject`, `T5_MovingActively`, `T5_Gesturing`, `T5_Talking`, `T5_Walking`, `T5_Embracing`, `T5_Pointing`, `T5_Listening`, `T5_Working`, `T5_BeingEmbraced`, `T5_ViolentAction`, `T5_Playing`, `T5_EatingDrinking`, `T5_Reading`, `T5_Sleeping`, `T5_Crying`, `T5_AnimalNoise`, `T5_Giving` |
| **T6** | Follow-up yes/no question, asked for a small subset of images; gates T7 | `T6_Yes`, `T6_No` |
| **T7** | Type of interaction (multi-select), populated almost only where `T6_Yes = 1` | `T7_Embracing`, `T7_Communicating`, `T7_Comforting`, `T7_Recreation`, `T7_Teaching`, `T7_Playing`, `T7_Reading`, `T7_Eating`, `T7_CoPresent`, `T7_HouseholdWork`, `T7_OutdoorLabor`, `T7_CannotTell` |

> The exact wording of the T6 and T7 prompts is not documented in the files. The descriptions above should be confirmed against the annotation protocol.

#### How to read the values

Annotation columns hold a **consensus** across annotators:

| Value | Meaning |
|---|---|
| `1` | annotators agreed the option applies |
| `0` | annotators agreed it does not apply |
| `NaN` | **no consensus, or the question was not asked** |

`NaN` is not `0`. Computing `(df["T1_Man"] == 1).mean()` over all rows counts every no-consensus image as "no man". The notebook avoids this by only using rows that have consensus for the task in question (see "Consensus coverage" below).

Further structure:

- Within a task, a row is either fully populated or fully `NaN` (e.g. all nine `T1_*` columns are present or all absent).
- Task answers are populated essentially only for images with `T0_Yes = 1`. T0 itself is `NaN` for about 8% of rows.
- T2 is single-answer (exactly one of Outdoors / Indoors / Both is 1). T1, T3, T5 and T7 are multi-select.

#### Duplicate rows ("twins")

The file has 71,843 rows but only **66,424 unique images** (`dataset` + `filename`). 5,419 images appear under two `subject_ids`. In almost all cases one row is annotated and the other is empty; the empty row nearly always (5,407 of 5,409) has a much higher `subject_ids` (116,000,000 and up) than the annotated one (109,000,000 to 110,300,000). In 12 cases both rows are annotated. The notebook keeps one row per image, preferring the annotated row and then the lowest `subject_ids`.

### 2. `DATA_PicturingStories_IA_Metadata.csv` and `..._ICDL_Metadata.csv`

One row per image (`filename` is unique within each file): 31,041 rows for IA and 35,398 for ICDL. Join to the wide file on `dataset` + `filename`. The notebook merges only the ICDL `language` column (see 0.3).

Columns shared by both files:

| Column | Description |
|---|---|
| `filename`, `book_id`, `url`, `Title`, `language` | Image and book identifiers and title. IA has 7 languages; ICDL has 35. |
| `work_group`, `work_n_books` | Groups together different editions or copies of the same work, and the number of books in the group. Filled for all IA rows but only for 24,724 ICDL rows. |
| `phash` | Perceptual image hash |
| `low_detail` | `True` for images flagged as low detail (395 IA, 2,234 ICDL) |
| `image_dup_group` | Near-duplicate image group, filled only for images that have duplicates (153 IA, 1,693 ICDL) |
| `confirmed_illustration` | `True` when the image is a confirmed illustration. After deduplication this matches `T0_Yes = 1` exactly: 27,878 IA, 16,165 ICDL. |

Fields that exist in only one corpus (the other file keeps the columns but leaves them empty):

| Corpus | Columns |
|---|---|
| **IA only** | `Author`, `Topics`, `publication_date`, `decade`, `publisher`, `pub_place`, `pub_region` |
| **ICDL only** | `Genre`, `Type` (Fiction / Non-fiction / Unknown), `Abstract`, `Published`, `Published_in`, `Publisher`, `Contributed_by`, `ISBN` |


---

## The notebook: `NEW_ANALYSIS.ipynb`

### Requirements

- Python 3 with `pandas`, `numpy`, `scipy`, `scikit-learn`, `matplotlib`, `IPython`
- `fighting_words_py3` (Hessel's implementation of Monroe et al.'s Fightin' Words). It must be importable from the notebook directory.

### Running it

1. Put the three CSVs in `data/` (or change `DATA_DIR` in the setup cell).
2. Run all cells top to bottom. The notebook takes a couple of minutes, most of it the Fightin' Words figures.

### Structure

| Section | What it does |
|---|---|
| **0. Setup** | Load the three tables; drop twin rows; keep only illustrations (`T0_Yes = 1`); build the groups HIST, CONT, EN and WORLD; build the clear-setting subsets (setting is Indoors or Outdoors, not "Both"); print consensus coverage; define helper functions and the Fightin' Words helper |
| **1. Context** | 1.1 character type presence; 1.2 character group presence (male / female / adult / child, with male:female and adult:child ratios); 1.3 setting given character |
| **2. The Natural Child** | 2.1 indoor/outdoor ratio; 2.2 ratio given children; 2.3 G² and Fisher tests of whether children, adults, men and women differ in appearing outdoors; 2.4 architecture in outdoor images; 2.5 most common actions by setting; 2.6 Fightin' Words for distinctive actions by character and setting |
| **3. The Secluded Child** | 3.1 accompanied vs unaccompanied children; 3.2 aloneness and setting; 3.3 actions of accompanied vs alone children; 3.4 single vs multiple children (**blocked**); 3.5 T1 vs T5 data checks; 3.6 seclusion and fantastic characters (TODO) |
| **4. English vs non-English** | Language breakdowns for IA and ICDL |

### Key helpers

- `add_flags(d)`: adds the `has_T1`, `has_T2`, `has_T3` and `has_T5` consensus indicators and the boolean columns `is_child`, `is_adult`, `is_male`, `is_female`, `is_outdoor` and `is_indoor`. The notebook also keeps the original `has_male`, `has_female`, `has_adult` and `has_child` names.
- `contingency_table(df, row_var, col_var)`: prints a 2x2 table with the G² test and Fisher's exact test. It handles zero cells.
- `only_types(d, keep)`: selects images whose T1 consensus contains at least one of the listed characters and none of the other T1 types (e.g. only boys/girls).
- `action_docs(d)`: turns each image into a "document" of its T5 actions, the input for Fightin' Words.
- `action_shares(d)`: share of all action mentions, the wide-format equivalent of the old `value_counts(normalize=True)`.
- `fighting_words(...)`: runs and plots one comparison. Positive z-scores mean distinctive to the first group. It skips comparisons where either side has fewer than `MIN_FW_DOCS` (30) images.

### Group sizes and consensus coverage

Group sizes after deduplication and filtering to illustrations: HIST 27,878; CONT 16,165; EN 3,378; WORLD 12,787. The share of those illustrations that reached consensus on each task:

| | HIST | CONT | EN | WORLD |
|---|---|---|---|---|
| T1 characters | 0.857 | 0.540 | 0.546 | 0.538 |
| T2 setting | 0.853 | 0.541 | 0.550 | 0.539 |
| T3 objects | 0.838 | 0.522 | 0.530 | 0.520 |
| T5 actions | 0.405 | 0.381 | 0.388 | 0.379 |

Coverage differs a lot between corpora, so every share in the notebook is computed over rows with consensus for that task, and the notebook reports `n` alongside results. Compare HIST and CONT with this in mind.

---

### Limitations of the wide format

The old `T5` column recorded actions per character type with counts, for example `BOY[n=2]{LOOKING;STANDING} | WOMAN[n=1]{...}`. The wide file only has image-level action flags and no character counts. As a result:

- **Not reproducible** (marked as blocked in the notebook): single vs multiple children, "ghost children" (children in T5 but not T1), per-character action checks, and the gender breakdown within single children. Rebuilding these needs a long-format T5 table (character x action x count) or counts added to the wide file.
- **Changed method:** the old child-vs-adult Fightin' Words used each character type's own actions. The new version uses image-level actions and restricts child/adult comparisons to **character-only images** (only boys/girls, or only men/women). The "most common actions" tables count the actions of all characters in images that contain a child, as the old explode-based code did.

## Open items

- Fantastic characters and seclusion: P(child, no adult, mythical or animate-object character present).
- "Pure nature" (outdoor, no architecture) and independence (child, no adults).
