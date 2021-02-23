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
3. Unfortunately, the script above creates arrays of predictions and later on we realized that we need dictionaries mapping image ids to their probabilities instead. Since the above code takes several hours to run for the train set, instead of modifying it and rerunning, we created an additional script that solves the problem and runs in milliseconds. Go back to the `Multimodal-NLP` folder and run the following commands.
- train
```
python data/add_img_id_to_gender_race_probs.py --filepath <absolute\path\to>\Multimodal-NLP\dataset\train.jsonl
```
- dev (seen)
```
python data/add_img_id_to_gender_race_probs.py --filepath <absolute\path\to>\Multimodal-NLP\dataset\dev_seen.jsonl
```
- test (seen)
```
python data/add_img_id_to_gender_race_probs.py --filepath <absolute\path\to>/Multimodal-NLP/dataset/test_seen.jsonl"
```
