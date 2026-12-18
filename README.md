# Knee Osteoarthritis Detection and Severity Classification — YOLOv4-tiny

Code, trained weights, configuration files and dataset split lists for:
"Automatic Knee Osteoarthritis Detection and Severity Classification from Radiographs Using YOLOv4-tiny"
(Manuscript ID: JDH-703, Journal of Digital Health)

## Contents
- `knee_oa_yolov4_tiny_pipeline.ipynb` — Google Colab notebook with the full pipeline (data preparation, training, evaluation)
- `custom-yolov4-tiny-detector_best.weights` — trained weights (best validation-mAP checkpoint)
- `custom-yolov4-tiny-detector.cfg` — Darknet network configuration
- `data/obj.data`, `data/obj.names` — Darknet data file and class names (Normal, Doubtful, Mild, Moderate, Severe)
- `data/train.txt`, `data/valid.txt`, `data/test.txt` — exact image lists of the training, validation and test subsets
- `test_results_corrected (1).txt` — test-set results

## Dataset
Gornale, S. & Patravali, P. (2020). Digital Knee X-ray Images, V1. Mendeley Data.
DOI: 10.17632/t9ndx37v5h.1 (CC BY 4.0). The radiographs are not redistributed here.

## Method summary
1,650 radiographs → 17 duplicates removed → 1,633 unique images → stratified 70/20/10 split by class
(1,143 / 327 / 163) → augmentation of the training subset only (4,572 images) → YOLOv4-tiny training with Darknet.
Validation and test images were never augmented. Full methodology: manuscript, Section 3.

## Reproducing the results
1. Download the dataset from the DOI above.
2. Open the notebook in Google Colab and run the cells in order.
3. Evaluation uses a confidence threshold of 0.25; when several boxes are detected in an image,
   the class of the highest-confidence box is taken as the image-level prediction.

## Main results (test subset, 163 images)
Accuracy 74.85% (122/163); mAP@0.50 81.10%. Validation mAP@0.50: 83.46%.

## Software
Python 3, NumPy 2.1.3, SciPy 1.16.3, scikit-learn 1.6.1, OpenCV, Darknet (YOLOv4-tiny).

## Citation
Citation details will be added upon publication.

## License

These files are provided for research reproducibility purposes, consistent with the CC BY 4.0 license of the source dataset.
