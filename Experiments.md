
*  Added Filter Text  
  `python -u train_uniter.py --config config/uniter-base.json --data_path ./dataset --model_path ./model_checkpoints --pretrained_model_file uniter-base.pt --feature_path ./dataset/own_features --lr 3e-5 --scheduler warmup_cosine --warmup_steps 500 --max_epoch 30 --batch_size 16 --patience 5 --gradient_accumulation 2 --model_save_name meme.pt --seed 43 --filter_text`

* Running bash file for hyperparameters finding
  `bash hp_tuning.sh` by using `bash hp_tuning.sh | tee logs_bash.txt `