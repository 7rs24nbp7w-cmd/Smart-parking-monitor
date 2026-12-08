# Smart Parking Space Availability Monitor

**Team:** (add names and student IDs)

## 1. Problem
Classify every stall seen by a fixed parking-lot camera as free or occupied, reliably across weather conditions.

## 2. Data
PKLot, three camera views (PUCPR, UFPR04, UFPR05). 1308 sampled frames, 71040 labelled stalls.
Train/test split is by day, so no day appears in both (48336 train and 22704 test stalls).

## 3. Method
1. Fixed ROI polygon per stall, perspective-warped to 64x64 pixels.
2. CLAHE contrast normalisation.
3. Features: edge density, gradient magnitude, Laplacian variance, intensity and saturation statistics, plus each value divided by the per-image median.
4. Classifiers: single threshold on edge density (baseline), random forest, RBF SVM.
5. Temporal smoothing: centred mean of probabilities over 3 consecutive frames.

## 4. Results (test accuracy, %)
| group | Threshold baseline | Random forest | SVM | RF + smoothing |
|---|---|---|---|---|
| ALL | 76.77 | 98.11 | 98.07 | 98.2 |
| Cloudy | 71.96 | 98.35 | 99.12 | 98.55 |
| Rainy | 77.13 | 99.28 | 99.09 | 99.35 |
| Sunny | 81.93 | 96.33 | 95.54 | 96.33 |

### Random forest with smoothing, per camera and weather (%)
| lot | Cloudy | Rainy | Sunny |
|---|---|---|---|
| PUCPR | 98.66 | 99.8 | 96.99 |
| UFPR04 | 97.29 | 97.79 | 95.57 |
| UFPR05 | 99.47 | 99.34 | 96.29 |

### Smoothing window sweep
N=1: 98.11%, N=3: 98.20%, N=5: 97.85%, N=7: 97.78%

### Most important features
val_std (0.25), gray_std (0.17), grad_mean (0.14), edge_density (0.11), gray_mean_rel (0.07)

![confusion matrices](confusion_matrices.png)

## 5. Error analysis
409 of 22704 test stalls are wrong: 259 free stalls reported occupied and 150 occupied stalls reported free.
The weakest combination is UFPR04 in Sunny weather (95.57%).
Review the examples below and describe the causes you see.

![error examples](error_examples.png)

## 6. Limitations and future work
- Stall polygons that overlap neighbouring cars or grass can cause false alarms; shrinking the polygons is worth testing.
- Strong sunlight (shadows, over-exposure) is a likely source of errors.
- The model was tested on new days from the same three cameras, not on an unseen parking lot.
- ROIs are fixed, so a moved camera needs new polygons.
