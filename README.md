# Smart Parking Space Availability Monitor

Computer Vision course project (Project 8).

**Team:** Ahad Aljishi (202101357), Ghala Alajmi (202200529), Ragad Alfadhli (202201581)

A classical computer vision system that looks at a fixed parking-lot camera frame and labels every
stall as free or occupied, tested across sunny, cloudy and rainy weather on the PKLot dataset.

## Result

Random forest with three-frame temporal smoothing, on held-out camera-days:

| Method | Accuracy |
|---|---|
| Threshold baseline | 76.8% |
| Random forest | 98.1% |
| SVM | 98.1% |
| Random forest + smoothing | 98.2% |

Accuracy by weather for the final model: Cloudy 98.6%, Rainy 99.4%, Sunny 96.3%.
See the report for per-camera results, error analysis and a note on repeated sampled frames.

## What is in this folder

| File | Purpose |
|---|---|
| `Smart_Parking_Monitor.ipynb` | The full code with saved outputs from the final Colab run |
| `Smart_Parking_Monitor_Report.docx` | Project report |
| `Smart_Parking_Monitor_Slides.pptx` | Presentation slides |
| `evaluation_dataset.zip` | Evaluation dataset: 238 held-out frames, XML files, `annotations.csv`, `rois.json`, README |
| `results/` | Metrics, predictions, ground truth, features, ROIs, trained model, figures |
| `requirements.txt` | Python libraries used |

## How to run

The pipeline runs in Google Colab on a CPU runtime.

1. Open [Google Colab](https://colab.research.google.com) and upload `Smart_Parking_Monitor.ipynb`.
2. Create a Kaggle API token. In Colab open the Secrets panel, add a secret named `KAGGLE_API_TOKEN`
   and switch on notebook access.
3. Run all cells from the top. The first run downloads the PKLot dataset (about 10.7 GB).
4. The notebook writes the model, tables, figures and evaluation dataset to `/content/parking`.
5. The last cell launches the Gradio dashboard.

Running the notebook locally also works if the libraries in `requirements.txt` are installed and
the PKLot dataset is placed under `parking_work/data`.

## Notebook outline

1. Setup, data download, image index, sampling and train/test split
2. ROI masks (`rois.json`)
3. Ground truth annotations
4. Features and threshold baseline
5. Random forest, SVM and temporal smoothing
6. Frame viewer (ipywidgets)
7. Evaluation by weather, confusion matrices and error analysis
8. Export of model and tables
9. Gradio dashboard functions
10. Evaluation dataset package
11. Self-checks
12. Report data export
13. Dashboard launch

## Dashboard demo

1. Run the last cell and open the Gradio link.
2. **Single image tab:** upload a frame from `evaluation_dataset.zip` (`images/<camera>/<weather>/<date>/`),
   choose the matching camera, press Analyse. Green stalls are free and red stalls are occupied.
3. **Image sequence tab:** upload several consecutive frames from one camera, choose the smoothing
   window and press Analyse sequence for the occupancy chart and CSV log.

Frames must keep their original resolution.

## Method summary

Fixed ROI polygon per stall, perspective warp to 64x64, CLAHE, edge/gradient/texture/intensity
features with per-image relative versions, then threshold, random forest or SVM, then a
three-frame temporal average of the probabilities.
