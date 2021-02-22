# Create files with gender and ethnicity predictions for train, dev and test set
1. Pull this repository: https://github.com/blazejdolicki/deepface It is primarly based on the `deepface` library, but contains some additional code to customize it for our needs. This repo should be in the same folder as the `Multimodal-NLP` repo.
Your directory should like like this:
```
> deepface
> Multimodal-NLP
  |
  > data
    - gender_race_predictions.py
```

2. Go to the `data` folder of the `Multimodal-NLP` repository and execute the following command:
```
python gender_race_predictions.py --filepath <absolute\path\to>\Multimodal-NLP\dataset\dev_seen.jsonl --feature_dir <absolute\path\to>\Multimodal-NLP\dataset\own_features
```