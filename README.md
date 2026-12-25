# Ancient Script Detection: Brahmi Character Recognition

Recognising single characters of Brahmi, an ancient Indian script, from images.

## Project files
| File | Description |
|---|---|
| [DL_Brahmi_Script.ipynb](DL_Brahmi_Script.ipynb) | Full code, explanations and outputs |
| [requirements.txt](requirements.txt) | Python libraries used |
| [images/](images/) | Charts from the notebook |

## Dataset
[Brahmi dataset on Kaggle](https://www.kaggle.com/datasets/gautamneha/brahmi-dataset). Please cite "The Dataset for Printed Brahmi Word Recognition", as the dataset page asks.

- The training folder has 170 classes with 25 images each (4,250 images)
- 301 duplicate images were removed
- 165 classes remained with enough images to use
- Split: 2,746 training, 588 validation, 589 test

## Workflow
1. Image checks and exploratory analysis
2. OpenCV preprocessing (blur, threshold, padding, resize to 96x96)
3. Data augmentation
4. CNN, and MobileNetV2 transfer learning with fine-tuning
5. Eight classic machine learning models
6. Testing on unseen images

![Sample characters](images/sample_characters.png)
![Augmented images](images/augmented_images.png)

## Results
The simple CNN was selected on validation accuracy (0.990, against 0.912 for MobileNetV2).

| Model | Test accuracy | Precision (macro) |
|---|---|---|
| **CNN (final)** | **0.986** | **0.983** |
| SVM | 0.944 | 0.954 |
| Logistic Regression | 0.939 | 0.953 |
| Random Forest | 0.908 | 0.909 |
| Extra Trees | 0.903 | 0.913 |
| Decision Tree | 0.864 | 0.882 |
| K-Nearest Neighbours | 0.812 | 0.816 |
| Ridge Classifier | 0.710 | 0.726 |
| Naive Bayes | 0.706 | 0.701 |

Top-5 accuracy of the CNN: 0.997

![CNN accuracy](images/cnn_accuracy.png)
![Accuracy comparison](images/accuracy_comparison.png)
![Prediction test](images/prediction_test.png)

## How to run
1. Download the dataset from Kaggle, extract it and upload the folder to **MyDrive/Colab Notebooks** in Google Drive.
2. Open [the notebook](DL_Brahmi_Script.ipynb) in Google Colab and select a T4 GPU.
3. The notebook looks there for a folder with "brahmi" in its name.
4. Choose **Runtime > Run all**.

## Limitations and future work
- It classifies one cropped, printed character; it does not read full inscriptions.
- The test images come from the same printed collection as the training images, so accuracy on stone carvings or manuscripts is likely to be much lower.
- Output is a class number, not yet the matching letter.
