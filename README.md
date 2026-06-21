# Supporting Information for Logic Data Generation

This repository contains the training and evaluation datasets used for the
logic data generation experiments.

## Layout

```text
training_data/
  500/
    train.jsonl
    val.jsonl
  1500/
    train.jsonl
    val.jsonl
  2500/
    train.jsonl
    val.jsonl

evaluation_data/
  in_sample_test.jsonl
  ood_test_50.json
  near_form_ood_120.jsonl
  strict_near_form_ood_74.jsonl
```

The JSONL training files contain one JSON object per line. Evaluation files
contain multiple-choice logic questions and their reference answers.
