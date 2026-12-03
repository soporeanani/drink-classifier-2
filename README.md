# Drink Classifier – Second Pipeline (CS156)

Classifies photos of five drinks (cappuccino, hot chocolate, iced latte, iced matcha, warm matcha)
and compares three approaches built on MobileNetV2:
1. Frozen MobileNetV2 (baseline from the first pipeline)
2. Fine-tuned MobileNetV2
3. Cascade of four binary SVM classifiers

## Contents
This repository contains a single Colab notebook, `Second Pipeline.ipynb`, which has been run and contains all outputs. Open it to see the full pipeline.

## Data
The photos are stored in Google Drive: [data folder](https://drive.google.com/drive/folders/1gOH21H1ZL4xfcV6c63zY5nsJVuWehZGN?usp=drive_link). The notebook reads them from Google Drive paths
(`/content/drive/MyDrive/...`), so to run it yourself, copy the data to your own Drive and adjust
the paths in the first cell.

## First pipeline
https://github.com/soporeanani/drink-classifier
