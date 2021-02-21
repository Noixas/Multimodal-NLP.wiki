Flags used that increase score to 0.7758

* --pos_wt  2
* --upsample_multiplier  3
* --filter_text


Changes in code:
* Added extra linear layer in ``meme_uniter.py``  with a ReLu
* Normalize_img images as default. (Can be disabled by `--no_normalize_img`)