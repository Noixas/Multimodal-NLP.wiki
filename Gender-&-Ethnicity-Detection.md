# Create files with gender and ethnicity predictions for train, dev and test set
1. Pull this repository: https://github.com/blazejdolicki/deepface It is primarly based on the `deepface` library, but contains some additional code to customize it for our needs. This repo should be in the same folder as the `Multimodal-NLP` repo. You might need to install the `requirements.txt` of the Deepface repository and update TensorFlow to 2.x.x.
Your directory should like like this:
```
> deepface
> Multimodal-NLP
  |
  > data
    - gender_race_predictions.py
```

2. Go to the `data` folder of the `Multimodal-NLP` repository and execute the following command for each data split:
- train
```
python gender_race_predictions.py --filepath <absolute\path\to>\Multimodal-NLP\dataset\train.jsonl --feature_dir <absolute\path\to>\Multimodal-NLP\dataset\own_features
```
- dev (seen)
```
python gender_race_predictions.py --filepath <absolute\path\to>\Multimodal-NLP\dataset\dev_seen.jsonl --feature_dir <absolute\path\to>\Multimodal-NLP\dataset\own_features
```
- test (seen)
```
python gender_race_predictions.py --filepath <absolute\path\to>\Multimodal-NLP\dataset\test_seen.jsonl --feature_dir <absolute\path\to>\Multimodal-NLP\dataset\own_features
```