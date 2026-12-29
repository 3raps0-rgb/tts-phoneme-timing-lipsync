# Phoneme timing from the TTS time warp for blendshape lip sync: a small study with Audio2Face-3D and a coarticulation model

*Technical report, December 2026.*

## Abstract

Game characters that speak through a text-to-speech (TTS) system can drive their lips from the
audio, from the phonemes, or from both. The phoneme times, though, are often not where the sounds
end up: voice post-processing changes the speaking rate unevenly. We look at one such pipeline:
a KittenTTS voice followed by post-processing that re-times every 12.5 ms frame. We pass the
post-processing time warp through to the phoneme times, so each phoneme gets its start and end in
the final audio. We test this with two lip-sync methods on an ICT FaceKit head with ARKit
blendshape names. One is NVIDIA Audio2Face-3D v2.3 (audio input) with a small phoneme layer on
top; the other is a phoneme-only Cohen–Massaro coarticulation model fitted to Audio2Face-3D's
output. On 8 test lines scored with SyncNet, exact timing improved the phoneme-only model on all
8 lines (mean LSE-D 11.44 → 9.60, mean LSE-C 2.70 → 4.94). The audio-driven method changed less
and not on every line (better on 5 of 8 lines). The study is small: one voice, one face, 8 test
lines, and an automatic metric with no human ratings.

## 1. Introduction

A common way to animate a talking game character is to map phonemes to mouth shapes (visemes) and
blend them over time [1, 2]. Another is to let a network predict the face from the audio [3, 4].
When the audio comes from a TTS model, the phonemes and their durations are available for free,
since the duration model predicts them. That holds only as long as nothing changes the timing
after the TTS model. In our pipeline something does: a post-processing stage gives each character
their own speaking rate and rhythm.

This report asks two narrow questions:

1. How far apart are the TTS model's phoneme times and the sounds in the final audio, and can
   the exact times be recovered cheaply?
2. Does using the exact times change lip-sync quality, as measured by SyncNet, for an
   audio-driven method and for a phoneme-only method?

## 2. Setup

**Speech.** KittenTTS 0.4.1 (a StyleTTS2-style model) renders each sentence from IPA tokens with
a predicted duration per token, in 25 ms alignment frames (600 samples at 24 kHz). The renderer
trims 2000 samples from the end of each sentence. Post-processing then:

- changes vocal-tract length by resampling;
- re-times the audio with PSOLA. Each 12.5 ms frame gets a stretch factor from the voice's rate
  and from whether the frame is a vowel, a consonant, an unstressed syllable or a pause, plus
  random jitter per syllable;
- shapes pitch and spectrum.

All tests use one voice (male, child age group, "secondary" education, "middle" class profile,
neutral emotion).

**Face.** An ICT FaceKit head [5] with ARKit-named expression shapes. The engine is written in
Rust; scoring tools are in Python.

**Audio-driven method (A2F).** Audio2Face-3D v2.3 "Mark" [4], run on the CPU with the tract-onnx
library. Its output is solved into ARKit weights and retargeted to the ICT shapes. A small phoneme
layer then adds three things from the phoneme times: lip closure on m/b/p, lip rounding on
o/u/w, and lower lip to upper teeth on f/v. Exponential onset and decay curves start and end each
stretch of speech.

**Phoneme-only method (PHON).** A dominance blend in the style of Cohen and Massaro [1]. Each
sound p has a target pose T_p and a dominance A_p for each blendshape. At time t, each token's
dominance falls off as exp(−d/θ), where d is the distance from t + shift to the token's interval.
The pose is the dominance-weighted mean of the targets. T and A are fitted to A2F's output, before
the phoneme layer, on 30 training lines from the same voice. A = 1/(variance + ε) for each sound
and shape, and T comes from least squares through the blend. θ, the shift and ε are picked on 6
held-out training lines. The same phoneme layer and onset and decay curves are applied on top.
PHON costs about 2 ms per line and a 24 KB table; A2F costs 2–7 s of CPU per 4 s line and a
73 MB network.

**Metrics.**

- SyncNet [6] LSE-D (lower is better) and LSE-C (higher is better), computed the same way as in
  the Wav2Lip evaluation [7], on 1280×900 renders at 25 fps. SyncNet was trained on real video,
  and its scores agree only weakly with human judgement [8]. We use it only to compare variants
  on the same renders.
- SyncNet's best audio–video offset, in frames.
- A pixel check of whether the lips meet during m/b/p.
- Fit error: mean absolute blendshape difference to A2F on the held-out training lines.

**Test data.** 8 test lines that are not in the training set: six everyday sentences, the phrase
"Boot loader. The boot loader loads the old road map." and a two-sentence greeting.

## 3. Recovering the exact phoneme times

**Old mapping.** The token runs between pauses were stretched linearly onto the stretches of
sound found by loudness (10 ms frames above the peak −35 dB, joining gaps under 100 ms).

**Exact mapping.** The post-processing already computes where every input frame lands in the
output: it uses that map to place the PSOLA pitch marks. We return this map with the audio,
compose it with the resampling step, and pass every token boundary through it. The voice tool
writes the result next to the audio. The audio itself is unchanged; we checked it is
byte-identical. Cost: one array lookup per token.

**Checks.**

- On one line we warped the loudness envelope of the raw TTS audio through the map and
  cross-correlated it with the final audio's envelope. The best lag was 0 at 10 ms resolution.
- Across 38 lines, post-processing made speech 0.844 times its raw length overall: vowels 0.84,
  consonants 0.86, pauses 0.83, and individual tokens 0.75–0.95 (10th–90th percentile). Because
  the change is uneven, a linear stretch cannot follow it.
- Against the exact times, the old mapping placed tokens 140–257 ms early on average per line,
  and up to 340 ms.

**The TTS alignment itself.** On one line, the bursts of /b/ and /p/ in the raw TTS audio came
15–80 ms before the duration model's token starts. So even the TTS model's own alignment is a
little late against its audio. In PHON the fitted shift absorbs this: it came out at +0.06 s,
meaning the mouth leads the tokens.

**All tokens get a pose.** The TTS vocabulary has 178 symbols: punctuation, Latin letters, IPA
letters and marks. Of these, 42 sounds had 6 or more frames in the training lines and got a fitted
pose. Every other symbol borrows the fitted pose of a sound with the same visible articulation, for
example θ → ð, ʧ → ʃ, ɾ → t and ʔ → h; the groups are bilabial, labiodental, dental, alveolar,
postalveolar, velar, glottal, and vowels by height, backness and rounding. The engine and the
fitting script read the same table, and a test checks that every vocabulary symbol reaches a
fitted sound.

## 4. Results

**Fit.** Held-out fit error of PHON to A2F:

| | Held-out error |
|---|---|
| Still mouth (training mean) | 0.0258 |
| PHON, old timing | 0.0182 |
| PHON, exact timing | 0.0162 |

Both PHON variants were fitted on the same grid: θ from 0.02 to 0.24 s, shift from −0.16 to
+0.12 s, and four values of ε.

**SyncNet.** Mean over the 8 test lines:

| Method | Timing | LSE-D ↓ | LSE-C ↑ | Best offset (frames) | m/b/p lips closed |
|---|---|---|---|---|---|
| A2F + phoneme layer | old | 9.40 | 5.34 | 0 on all lines | 28 / 38 |
| A2F + phoneme layer | exact | 9.00 | 5.72 | 0 to +1 | 27 / 38 |
| PHON | old | 11.44 | 2.70 | −5 to 0 | 27 / 38 |
| PHON | exact | 9.60 | 4.94 | 0 to +1 | 29 / 38 |

Line by line:

- **PHON:** exact timing gave a lower LSE-D and a higher LSE-C on all 8 lines.
- **A2F:** exact timing was better on 5 of 8 lines and worse on 3. The mean change (−0.40 LSE-D,
  +0.38 LSE-C) is small next to the spread between lines.
- **PHON against A2F:** with exact timing PHON was still worse than A2F on 7 of 8 lines. It
  matched A2F on the "boot loader" line (LSE-D 9.45 against 9.48, LSE-C 3.61 against 3.58).

## 5. Discussion

The main result is simple. If post-processing changes the speaking rate, the phoneme times have
to go through the same time warp. Estimating them from loudness afterwards is not enough. The
error was not small: 4 to 6 video frames on average (at 25 fps) and up to 8.

The effect depends on how much a method relies on the phoneme times:

- **PHON** takes all its timing from the phonemes, so it gained the most, and its best
  audio–video offset moved to 0–1 frames on every line.
- **A2F** takes its timing from the audio. Only its small phoneme layer uses phoneme times, so it
  changed less, and not on every line.

PHON is fitted to A2F, so it cannot be expected to do better than A2F. With exact timing, the
remaining gap between them comes from what one pose per sound cannot express, not from timing.

## 6. Limitations

- **Small test:** one voice, one face, 30 training and 8 test lines, all in English. We report no
  confidence intervals; with 8 lines, only the PHON result (8 of 8 lines better) is consistent
  enough to rely on.
- **Metric:** SyncNet scores rendered faces with a model trained on real video, and LSE agrees
  only weakly with human judgement [8]. We ran no human study.
- **Evidence on the TTS's own late alignment** comes from a single line and is noisy.
- **Scope of the timing fix:** it applies to pipelines where the post-processing knows its own
  time map. A black-box voice changer would need forced alignment instead.

## 7. Conclusion

Passing the TTS post-processing time warp through to the phoneme times is cheap and exact, and it
removed a timing error of 140–260 ms on average. A phoneme-only coarticulation model fitted to
Audio2Face-3D gained on every test line from exact timing, and came close to Audio2Face-3D on
SyncNet at a much lower cost. The audio-driven method changed only slightly. These results come
from a small test and should be checked with more voices, more faces, other languages and human
ratings.

## References

1. M. M. Cohen, D. W. Massaro. Modeling coarticulation in synthetic visual speech. *Models and
   Techniques in Computer Animation*, 1993. Overview:
   https://resources.mpi-inf.mpg.de/FAM/publ/wscg2002.pdf
2. P. Edwards, C. Landreth, E. Fiume, K. Singh. JALI: an animator-centric viseme model for
   expressive lip synchronization. *ACM SIGGRAPH* 2016. https://dgp.toronto.edu/~elf/JALISIG16.pdf
3. T. Karras, T. Aila, S. Laine, A. Herva, J. Lehtinen. Audio-driven facial animation by joint
   end-to-end learning of pose and emotion. *ACM SIGGRAPH* 2017.
4. NVIDIA. Audio2Face-3D: audio-driven realistic facial animation for digital avatars. 2025.
   https://arxiv.org/abs/2508.16401 ; model: https://huggingface.co/nvidia/Audio2Face-3D-v2.3-Mark
5. R. Li et al. Learning formation of physically-based face attributes (ICT FaceKit). *CVPR* 2020.
6. J. S. Chung, A. Zisserman. Out of time: automated lip sync in the wild. *ACCV Workshops* 2016.
   Code: https://github.com/joonson/syncnet_python
7. K. R. Prajwal, R. Mukhopadhyay, V. P. Namboodiri, C. V. Jawahar. A lip sync expert is all you
   need for speech to lip generation in the wild (Wav2Lip). *ACM Multimedia* 2020.
8. https://arxiv.org/pdf/2511.04520 (on the weak match between LSE scores and human judgement).
