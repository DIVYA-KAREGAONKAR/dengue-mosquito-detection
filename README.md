(# Mosquito Detection — YOLOv8 training

This repository contains a Colab-oriented training script that trains a YOLOv8 model to detect Aedes (dengue vector) mosquitoes.

Prerequisites
- Python 3.8+ and `pip`.
- Install dependencies:

```bash
pip install -r requirements.txt
```

Quick notes about `train.py`
- The script is written for Google Colab and uses `google.colab.drive` to mount Google Drive and extract a dataset ZIP.
- Paths in the script use `/content` and Google Drive locations (e.g. `/content/drive/MyDrive/mosquito_project`).
- The script creates a `data.yaml` file pointing to `train`, `val`, and `test` image folders and trains a YOLOv8 model using the `ultralytics` package.

How to run (Colab)
1. Open Google Colab and upload this repository or copy `train.py` into a Colab notebook runtime.
2. Make sure your dataset ZIP is uploaded to Google Drive and update `zip_path` in `train.py` if needed.
3. Run the notebook cells (or run `train.py` in a Colab cell). The script will:
	 - Mount your Drive
	 - Unzip the dataset to `/content/dataset/`
	 - Write `data.yaml` to your Drive dataset folder
	 - Train YOLOv8 and save results to the `project` path on Drive

How to run (locally)
- If you want to run locally (not in Colab), edit `train.py` to remove Colab-specific parts:
	- Remove `from google.colab import drive` and `drive.mount(...)`.
	- Set `zip_path` and `local_extract_path` to local filesystem paths (e.g. `./dataset.zip` and `./dataset/`).
	- Ensure the paths written into `data.yaml` match your local dataset layout.

Paths and outputs
- Trained weights and logs are saved under the `project` + `name` arguments passed to `model.train()`. Example final weights: `dengue_detector_v1/weights/best.pt`.

Inference (Colab quick test)
1. After training, upload an example image using the upload button (the script already includes the upload helper).
2. The script converts the uploaded image, runs inference with the trained `best.pt` model, shows annotated results, and prints detected species + confidence.

Notes
- `tensorflow` is only required if you plan to export models to TFLite (`model.export(format='tflite')`). Omit it if you don't need TFLite export to avoid a heavy install.
- If you run outside Colab, prefer `opencv-python-headless` in headless environments.

Contact
If you want, I can adapt `train.py` to run locally or containerize the training steps.
)

