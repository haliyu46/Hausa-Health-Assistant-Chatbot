---
dataset_info:
  features:
  - name: metadata
    dtype: string
  - name: conversations
    list:
    - name: content
      dtype: string
    - name: role
      dtype: string
  splits:
  - name: train
    num_bytes: 6850651
    num_examples: 8100
  - name: test
    num_bytes: 760984
    num_examples: 900
  download_size: 2290185
  dataset_size: 7611635
configs:
- config_name: default
  data_files:
  - split: train
    path: data/train-*
  - split: test
    path: data/test-*
---
