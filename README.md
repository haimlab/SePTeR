# SePTeR v1.0

SePTeR is a desktop tool for **preparing and analyzing HIV-1 Env sequence data** and estimating, for each query Env sequence, both:

- **Probability of resistance**
- **Estimated IC50**, based on the ranking of the query sequence(s) relative to a baseline panel of Env sequences tested *in vitro*

This repository contains a packaged app (`app.exe`), example inputs, and a short user manual (`Manual/Manual.pdf`). The README below is derived from that manual.

## What SePTeR can do

- Read **aligned** sequence data for analysis and resistance estimation
- View / visualize sequences
- Estimate resistance likelihood for sequences **individually or in batches**
- Visualize the **percentile** of predicted probabilities compared to baseline predictions
- Load and use **new predictive models** (pickled `.pkl`)
- Save the analysis merged with baseline predictions to an **Excel (`.xlsx`)** file

## Repository contents

- `app.exe`: SePTeR application executable
- `Manual/Manual.pdf`: usage guide (2 pages)
- `Manual/in_put.txt`: example aligned FASTA-like input (after HIVAlign)
- `Manual/xgb_model_trained.pkl`: example predictive model (pickle)
- `Manual/xgb_preds.csv`: example baseline predictions CSV
- `Images/`: app assets (icon/background)

## Quickstart

### 1) Align HIV-1 sequences (required)

SePTeR expects aligned amino-acid sequences. Use the Los Alamos National Lab HIVAlign portal:

- **HIVAlign**: `https://www.hiv.lanl.gov/content/sequence/VIRALIGN/viralign.html`

Procedure (per the manual):

1. Prepare amino acid sequences in **FASTA** format.
2. Paste or upload the sequences to HIVAlign.
3. Select **Protein** in the DNA/Protein window.
4. Select **HIV-1/SIVcpz/SIVgor** for the Organism.
5. Select **Env** for the Region.
6. If your sequences do not already include the **HXB2 reference**, check **“Insert a reference sequence”**.
7. Click **Submit**.
8. Provide a job title + email.
9. Download the resulting **aligned FASTA** output.

### 2) Load aligned sequences into SePTeR

In SePTeR:

- Go to **File > Load Aligned Seq**
- Select the `.txt` output produced by HIVAlign

**Note**: once uploaded, SePTeR trims aligned sequences to keep only the **856 positions of the HXBc2 strain**.

### 3) Load a predictive model (`.pkl`)

In SePTeR:

- Go to **File > Load Predictive Model**
- Select a **pickle** file (`.pkl`)

An example model is included at `Manual/xgb_model_trained.pkl`.

### 4) Load baseline predictions (`.csv`)

In SePTeR:

- Load the baseline predictions `.csv` (see the Manual’s Step 4)

The baseline predictions CSV should contain the following columns:

- **PatientID**: ID of sequences
- **PredictedProbability**: predicted probability from the model
- **PredictedClass**: predicted class (`0` = sensitive, `1` = resistant)
- **TrueClass**: true class (`0` = sensitive, `1` = resistant)
- **IC50**: true observed IC50 value (`0–5`)
- **Clade**: clade of patient (if available)
- **Percentile**: percentile of the predicted probability
- **DataSource**: source of data

An example baseline file is included at `Manual/xgb_preds.csv`.

### 5) Run analyses

SePTeR provides the following analyses (menu paths from the Manual):

- **Estimate Single Seq**: **Analyze > Estimate Single Seq**
  - Analyze one sequence at a time and see where its predicted probability falls vs baseline predictions.
- **Estimate All Seq**: **Analyze > Estimate All Seq**
  - Batch estimation for all sequences in the loaded aligned set.
- **Display Single Seq**: **Analyze > Display Single Seq**
  - Visualize amino acids at positions **within 7.5 Å of Temsavir** for a single sequence.
- **View All Seq**: **Analyze > View All Seq**
  - View those same positions (within 7.5 Å of Temsavir) for **all** sequences in a table.

### 6) Save results to Excel (`.xlsx`)

In SePTeR:

- Go to **File > Save Predictions**

This produces a new Excel file containing:

- Estimated resistance likelihood for all input sequences
- Baseline predictions merged in

New rows (your input sequences) are colored **orange** (per the manual).

## Example input

See `Manual/in_put.txt` for an example of the aligned sequence format SePTeR expects (HIVAlign output).

## Notes / troubleshooting

- If SePTeR can’t analyze sequences, double-check that you provided the **aligned HIVAlign output** (not raw FASTA).
- If baseline percentile visualizations look wrong, confirm the baseline CSV includes **Percentile** and that probabilities were generated consistently with the loaded model.

## Reference

- Full instructions: `Manual/Manual.pdf`