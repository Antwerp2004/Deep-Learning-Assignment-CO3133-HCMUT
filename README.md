# VinBigData CXR Detection (Kaggle + Detectron2 + wandb)

This project provides an end-to-end pipeline for training a chest X-ray abnormality detection model using Detectron2, fully runnable on Kaggle Notebooks without manual dataset download.

---

## Overview

* Task: Anomaly Detection for Chest X-ray dataset
* Framework: Detectron2
* Dataset: VinBigData Chest X-ray Abnormalities Detection
* Tracking: Weights & Biases (wandb)
* Model: Faster R-CNN (configurable)

---

## Dataset (Kaggle)

Dataset is loaded directly from Kaggle:

https://www.kaggle.com/c/vinbigdata-chest-xray-abnormalities-detection

### Add Dataset in Notebook

1. Open a Kaggle Notebook
2. Click "Add Data"
3. Search: vinbigdata
4. Add dataset

Mounted path:

```bash
/kaggle/input/vinbigdata-chest-xray-abnormalities-detection/
```

---

## Environment Setup (Kaggle)

Install required libraries:

```bash
pip install -q wandb
pip install -q 'git+https://github.com/facebookresearch/detectron2.git'
```

---

## Setup Weights & Biases (wandb)

### Get API Key

https://wandb.ai/authorize

### Login in Kaggle

```python
import wandb
wandb.login(key="YOUR_API_KEY")
```

### Initialize experiment

```python
wandb.init(
    project="vinbigdata-detectron2",
    name="kaggle-run",
    config={
        "lr": 0.00025,
        "batch_size": 2,
        "model": "faster_rcnn_R_50_FPN"
    }
)
```

---

## Data Paths

```python
DATA_DIR = "/kaggle/input/vinbigdata-chest-xray-abnormalities-detection"
TRAIN_IMG = f"{DATA_DIR}/train"
TEST_IMG = f"{DATA_DIR}/test"
ANNOTATION_FILE = f"{DATA_DIR}/train.csv"
```

---

## Convert CSV to COCO Format

VinBigData annotations are provided in CSV format and must be converted to COCO format.

```python
import pandas as pd

df = pd.read_csv(ANNOTATION_FILE)
print(df.head())
```

Steps:

* Group by image_id
* Convert bounding boxes
* Map class labels
* Save to train.json

---

## Register Dataset (Detectron2)

```python
from detectron2.data.datasets import register_coco_instances

register_coco_instances(
    "vinbigdata_train",
    {},
    "/kaggle/working/train.json",
    TRAIN_IMG
)
```

---

## Training

```python
from detectron2.engine import DefaultTrainer
from detectron2.config import get_cfg
from detectron2 import model_zoo

cfg = get_cfg()
cfg.merge_from_file(
    model_zoo.get_config_file("COCO-Detection/faster_rcnn_R_50_FPN_3x.yaml")
)

cfg.DATASETS.TRAIN = ("vinbigdata_train",)
cfg.OUTPUT_DIR = "/kaggle/working/output"
cfg.SOLVER.MAX_ITER = 2000

trainer = DefaultTrainer(cfg)
trainer.resume_or_load(resume=False)
trainer.train()
```

---

## Log Metrics to wandb

```python
wandb.log({
    "loss": 0.25,
    "iteration": 100
})
```

---

## Inference

```python
from detectron2.engine import DefaultPredictor

predictor = DefaultPredictor(cfg)
outputs = predictor(image)
```

---

## Evaluation Metrics

* mAP (mean Average Precision)
* IoU (Intersection over Union)
* Loss

---

## Tips for Kaggle

* Enable GPU (T4 or P100)
* Save outputs to /kaggle/working/
* Reduce MAX_ITER for testing
* Use wandb dashboard for tracking

---

## Common Issues

Detectron2 installation slow
Use Kaggle GPU environment

wandb not logging
Call:

```python
wandb.finish()
```

Out of memory

* Reduce batch size
* Resize images

---

## References

* https://github.com/facebookresearch/detectron2
* https://www.kaggle.com/docs
* https://wandb.ai

---
