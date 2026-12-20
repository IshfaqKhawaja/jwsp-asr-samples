# JWSP paper: validation audio and transcripts

Supporting material for the extended abstract [*Joint Weight-Space Programming (JWSP): Two-Agent Design of a Byte-Budgeted Compression Procedure*](paper/jwsp_q4_abstract.pdf). The paper takes a 486.32 MB fp32 IndicConformer RNN-T teacher
(romanised Hinglish dental dictation) and produces a browser ASR model whose 4-bit packed encoder is about half the
size of the deployed INT8 one.

- **Listening page (live):** <https://ishfaqkhawaja.github.io/jwsp-asr-samples/> (all clips: <https://ishfaqkhawaja.github.io/jwsp-asr-samples/all.html>, interactive viewer: <https://ishfaqkhawaja.github.io/jwsp-asr-samples/viewer.html>)
- **Listen:** [`index.html`](index.html) has 35 chosen validation clips with an audio player, the reference,
  and each model's transcript with its word errors marked. [`all.html`](all.html) has all 293 validation clips.
  Enable GitHub Pages for this repo (Settings → Pages → deploy from branch, `/` root) to open them in a browser;
  `SAMPLES.md` is the same selection as plain text.
- **Send examples:** [`viewer.html`](viewer.html) filters, sorts and searches all 293 clips. Tick *pick* on
  the clips you want, then *download offline page* (one HTML file with the audio embedded, a few hundred KB per clip,
  plays without internet) or *copy link to picks* (a link that opens the viewer on exactly those clips). The same
  file works when opened from disk: it then loads the audio and transcripts from the published site.
- **Audio:** `audio/val_real/` and `audio/val_dental/`, 16 kHz mono FLAC. The build checked that each file decodes to
  the same PCM samples as the source wav.
- **Transcripts:** `transcripts/validation_all.csv` (one row per clip: reference, every model's output, error counts),
  `transcripts/<split>_<model>.jsonl`, and `transcripts/summary.json` (WER, sizes, selection).

## Results (validation only)

WER in %, recomputed from the transcripts in this repo. The val_real and val_combined figures are the ones in the
paper. MB are decimal and come from
the browser ONNX files. ASR MB = encoder + decoder + joint; the VAD and speaker models in the app bundle are not
counted.

| model | encoder MB | ASR MB | val_real | val_dental | val_combined | gates | what it is |
|---|---|---|---|---|---|---|---|
| v5-v2 | 127.89 | 150.87 | 6.83 | 22.34 | 14.08 | reference | deployed reference, the teacher exported to INT8 (no compression edits) |
| q4all | 61.62 | 84.60 | 7.13 | 23.30 | 14.69 | pass | JWSP quant-only configuration, all 188 encoder weight tensors GPTQ 4-bit, packed storage (the paper's model) |
| q4nopw | 68.29 | 91.27 | 7.23 | 23.15 | 14.67 | pass | as q4all, pointwise convs left at INT8 |
| j60f | 59.82 | 82.80 | 8.85 | 30.67 | 19.04 | fail | JWSP width pruning to 60 MB + refit + fine-tuning (misses the WER gates) |

- Gates: val_real ≤ 7.33 and val_combined ≤ 15.08.
- Paired-bootstrap 95% CI of the WER change against v5-v2: q4all: val_real [-0.13, +0.73], val_combined [+0.14, +1.05]; q4nopw: val_real [-0.03, +0.86], val_combined [+0.09, +1.09]; j60f: val_real [+1.25, +2.81], val_combined [+3.92, +6.02].
- **Test sets:** not run. Every clip and number here is from the validation splits.

## The data

| subset | clips | what it is |
|---|---|---|
| val_real | 215 | scripted dental doctor–patient conversations read aloud, from a speaker who never appears in the training data |
| val_dental | 78 | segments from dental YouTube videos held out by video; mostly English speech |

val_combined is these two together (293 clips). References are lowercase romanised Hinglish with no
punctuation. Spelling variants are normalised to one form (for example `yeh` → `ye`), and model outputs are scored
after the same normalisation.

## How the samples on the listening page were chosen

The rule was fixed before the selection was run, and is applied per subset:

1. 10 clips drawn at random (seed `2026`), to show typical output;
2. the up to 4 clips where **q4all** makes the most *extra* errors relative to **v5-v2**;
3. the up to 4 clips where it makes the most *fewer* errors.

Items 2 and 3 show the largest changes in both directions, so the page shows what 4-bit storage costs as well as
where it happens to help. A clip picked by more than one rule is shown once with every tag. The chosen list is in
`transcripts/summary.json`. Every other clip is in `all.html` and the CSV.

## Caveats

- These are validation results. The test sets have not been scored yet.
- q4all applies no pruning, refit or fine-tuning. It is GPTQ at the configuration JWSP's allocator selects in
  quantisation-only mode, and running that path reproduces q4all's weights bit for bit. The 4-bit edit was added by
  one of the two design agents and has not been reviewed by the other (see the paper, §5).
- The val_combined CI for q4all excludes zero, so q4all is close to v5-v2 but not equal to it.

## Reproducing

The transcripts come from `measure_wer.py` (greedy RNN-T decoding of the browser ONNX bundles, ONNX Runtime). This
repo was built by `distill/paper/samples/build_samples_repo.py` in the project repository. That script copies the
existing outputs, recomputes WER and makes no new decodes.
