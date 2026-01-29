# RewardModelBasedOnCausalLM
You need to add the scoring prompt to the extra_info field of the Parquet file. Then, replace the files in this project with the files of the same names from verl v0.5.0. After that, you can use a causal language model for scoring without adding mlp in a reward model and finetuning it.
It contains some of my own debug code; you'll need to read and adjust it a bit.
