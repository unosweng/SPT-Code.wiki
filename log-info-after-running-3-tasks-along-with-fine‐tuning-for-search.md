[run.sh](https://github.com/unosweng/SPT-Code/blob/main/sources/run.sh)
```shell
# Check if DATE is provided as a command-line argument
if [ $# -ne 1 ]; then
    echo "Usage: $0 <date> (e.g., ./run.sh 12-25-13-10PM)"
    exit 1
fi

DATE="$1"

# Run the command with the provided date
# nohup python main.py --do-pre-train --pre-train-tasks mass --batch-size 16 \
--eval-batch-size 32 --cuda-visible-devices 0 --fp16 --model-name pre_train \
--pre-train-subset-ratio 0.001 --pre-train-parse-subset-ratio 0.01 \
--train-subset-ratio 0.001 --n-epoch 1 --n-epoch-pre-train 1 \
--remove-existing-saved-file > output-spt-code-2024-$DATE.log 2>&1 &

nohup python main.py --do-pre-train --pre-train-tasks cap,mass,mng --batch-size 16 --eval-batch-size 32 --cuda-visible-devices 0 --fp16 --model-name pre_train --n-epoch 1 --n-epoch-pre-train 1 --remove-existing-saved-file pre_train:fine_tune --pre-train-subset-ratio 0.1 --parse-subset-ratio 0.1 > output-spt-code-2024-$DATE.log 2>&1 &

# --copy-existing-saved-file pre_train_org
# --train-subset-ratio 0.001
# --n-epoch-pre-train was added to reduce running time.

```
```shell
[2024-03-30 15:48:31,698 | main.py | line 89] - DEBUG: COMMAND: main.py --do-pre-train --pre-train-tasks cap,mass,mng --batch-size 16 --eval-batch-size 32 --cuda-visible-devices 0 --fp16 --model-name pre_train --n-epoch 1 --n-epoch-pre-train 1 --remove-existing-saved-file pre_train:fine_tune --pre-train-subset-ratio 0.1 --parse-subset-ratio 0.1
[2024-03-30 15:48:31,699 | main.py | line 97] - DEBUG: Configurations:
+-----------------------------+--------------------------------------------------+
| Configuration               | Value                                            |
+-----------------------------+--------------------------------------------------+
| do_pre_train                | True                                             |
| pre_train_tasks             | cap,mass,mng                                     |
| do_fine_tune                | True                                             |
| only_test                   | False                                            |
| task                        | search                                           |
| trained_vocab               | ../pre_trained/vocabs/                           |
| trained_model               | ../pre_trained/models/all/                       |
| train_from_scratch          | False                                            |
| random_seed                 | 42                                               |
| n_epoch                     | 1                                                |
| n_epoch_pre_train           | 1                                                |
| batch_size                  | 16                                               |
| eval_batch_size             | 32                                               |
| beam_width                  | 5                                                |
| logging_steps               | 100                                              |
| cuda_visible_devices        | 0                                                |
| fp16                        | True                                             |
| remove_existing_saved_file  | pre_train:fine_tune                              |
| copy_existing_saved_file    | None                                             |
| dataset_root                | ../../dataset/                                   |
| train_subset_ratio          | None                                             |
| pre_train_subset_ratio      | 0.1                                              |
| parse_subset_ratio          | 0.1                                              |
| model_name                  | pre_train                                        |
| dataset_save_dir            | ../../dataset/dataset_saved                      |
| vocab_save_dir              | ../../dataset/vocab_saved                        |
| code_vocab_size             | 50000                                            |
| nl_vocab_size               | 30000                                            |
| code_vocab_name             | code                                             |
| ast_vocab_name              | ast                                              |
| nl_vocab_name               | nl                                               |
| max_code_len                | 256                                              |
| max_ast_len                 | 32                                               |
| max_nl_len                  | 64                                               |
| code_tokenize_method        | bpe                                              |
| nl_tokenize_method          | bpe                                              |
| no_ast                      | False                                            |
| no_nl                       | False                                            |
| d_model                     | 768                                              |
| d_ff                        | 3072                                             |
| n_head                      | 12                                               |
| n_layer                     | 12                                               |
| dropout                     | 0.1                                              |
| learning_rate               | 5e-05                                            |
| lr_decay_rate               | 0                                                |
| early_stop_patience         | 20                                               |
| warmup_steps                | 1000                                             |
| grad_clipping_norm          | 1.0                                              |
| gradient_accumulation_steps | 1                                                |
| label_smoothing             | 0.1                                              |
| mass_mask_ratio             | 0.5                                              |
| summarization_language      | java                                             |
| completion_max_len          | 32                                               |
| translation_source_language | java                                             |
| translation_target_language | c_sharp                                          |
| search_language             | java                                             |
| bug_fix_scale               | small                                            |
| output_root                 | ../outputs/pre_train_20240330_154831             |
| pre_train_output_root       | ../outputs/pre_train_20240330_154831/pre_train   |
| checkpoint_root             | ../outputs/pre_train_20240330_154831/checkpoints |
| model_root                  | ../outputs/pre_train_20240330_154831/models      |
| vocab_root                  | ../outputs/pre_train_20240330_154831/vocabs      |
| tensor_board_root           | ../outputs/pre_train_20240330_154831/runs        |
| use_cuda                    | True                                             |
| parallel                    | False                                            |
+-----------------------------+--------------------------------------------------+
[2024-03-30 15:48:31,699 | pre_train.py | line 47] - INFO: ****************************************************************************************************
[2024-03-30 15:48:31,699 | pre_train.py | line 48] - INFO: Initializing pre-training environments
[2024-03-30 15:48:31,700 | pre_train.py | line 53] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:48:31,700 | pre_train.py | line 54] - INFO: Loading and parsing datasets
[2024-03-30 15:48:31,700 | dataset.py | line 289] - INFO: Removing the existing file: ../../dataset/dataset_saved/pre_train.pk
[2024-03-30 15:48:31,910 | data_utils.py | line 387] - INFO:   Language: java
[2024-03-30 15:48:31,923 | data_utils.py | line 241] - INFO: ****************************************************************************************************
[2024-03-30 15:48:31,923 | data_utils.py | line 242] - INFO: java => The size of trimmed / original pre_train set to parse: 1095 / 10955
[2024-03-30 15:48:34,930 | data_utils.py | line 433] - INFO:     File: ../../dataset/pre_train/java/test.jsonl, 1096 samples
[2024-03-30 15:48:34,936 | data_utils.py | line 241] - INFO: ****************************************************************************************************
[2024-03-30 15:48:34,936 | data_utils.py | line 242] - INFO: java => The size of trimmed / original pre_train set to parse: 518 / 5183
[2024-03-30 15:48:36,350 | data_utils.py | line 433] - INFO:     File: ../../dataset/pre_train/java/valid.jsonl, 519 samples
[2024-03-30 15:48:36,550 | data_utils.py | line 241] - INFO: ****************************************************************************************************
[2024-03-30 15:48:36,550 | data_utils.py | line 242] - INFO: java => The size of trimmed / original pre_train set to parse: 1649 / 164923
[2024-03-30 15:48:41,499 | data_utils.py | line 433] - INFO:     File: ../../dataset/pre_train/java/train.jsonl, 1650 samples
[2024-03-30 15:48:41,499 | data_utils.py | line 435] - INFO:   java dataset size: 3265
[2024-03-30 15:48:41,499 | data_utils.py | line 387] - INFO:   Language: php
[2024-03-30 15:48:41,515 | data_utils.py | line 241] - INFO: ****************************************************************************************************
[2024-03-30 15:48:41,516 | data_utils.py | line 242] - INFO: php => The size of trimmed / original pre_train set to parse: 1401 / 14014
[2024-03-30 15:48:46,680 | data_utils.py | line 433] - INFO:     File: ../../dataset/pre_train/php/test.jsonl, 1398 samples
[2024-03-30 15:48:46,696 | data_utils.py | line 241] - INFO: ****************************************************************************************************
[2024-03-30 15:48:46,696 | data_utils.py | line 242] - INFO: php => The size of trimmed / original pre_train set to parse: 1298 / 12982
[2024-03-30 15:48:51,397 | data_utils.py | line 433] - INFO:     File: ../../dataset/pre_train/php/valid.jsonl, 1287 samples
[2024-03-30 15:48:51,458 | data_utils.py | line 241] - INFO: ****************************************************************************************************
[2024-03-30 15:48:51,459 | data_utils.py | line 242] - INFO: php => The size of trimmed / original pre_train set to parse: 5000 / 50000
[2024-03-30 15:49:09,248 | data_utils.py | line 433] - INFO:     File: ../../dataset/pre_train/php/train.jsonl, 4941 samples
[2024-03-30 15:49:09,249 | data_utils.py | line 435] - INFO:   php dataset size: 7626
[2024-03-30 15:49:09,249 | data_utils.py | line 387] - INFO:   Language: python
[2024-03-30 15:49:09,274 | data_utils.py | line 241] - INFO: ****************************************************************************************************
[2024-03-30 15:49:09,274 | data_utils.py | line 242] - INFO: python => The size of trimmed / original pre_train set to parse: 1491 / 14918
[2024-03-30 15:49:13,852 | data_utils.py | line 433] - INFO:     File: ../../dataset/pre_train/python/test.jsonl, 1492 samples
[2024-03-30 15:49:13,877 | data_utils.py | line 241] - INFO: ****************************************************************************************************
[2024-03-30 15:49:13,877 | data_utils.py | line 242] - INFO: python => The size of trimmed / original pre_train set to parse: 1391 / 13914
[2024-03-30 15:49:18,088 | data_utils.py | line 433] - INFO:     File: ../../dataset/pre_train/python/valid.jsonl, 1392 samples
[2024-03-30 15:49:18,507 | data_utils.py | line 241] - INFO: ****************************************************************************************************
[2024-03-30 15:49:18,507 | data_utils.py | line 242] - INFO: python => The size of trimmed / original pre_train set to parse: 2518 / 251820
[2024-03-30 15:49:26,418 | data_utils.py | line 433] - INFO:     File: ../../dataset/pre_train/python/train.jsonl, 2519 samples
[2024-03-30 15:49:26,419 | data_utils.py | line 435] - INFO:   python dataset size: 5403
[2024-03-30 15:49:26,419 | data_utils.py | line 387] - INFO:   Language: go
[2024-03-30 15:49:26,428 | data_utils.py | line 241] - INFO: ****************************************************************************************************
[2024-03-30 15:49:26,428 | data_utils.py | line 242] - INFO: go => The size of trimmed / original pre_train set to parse: 812 / 8122
[2024-03-30 15:49:27,674 | data_utils.py | line 433] - INFO:     File: ../../dataset/pre_train/go/test.jsonl, 813 samples
[2024-03-30 15:49:27,681 | data_utils.py | line 241] - INFO: ****************************************************************************************************
[2024-03-30 15:49:27,681 | data_utils.py | line 242] - INFO: go => The size of trimmed / original pre_train set to parse: 732 / 7325
[2024-03-30 15:49:28,775 | data_utils.py | line 433] - INFO:     File: ../../dataset/pre_train/go/valid.jsonl, 733 samples
[2024-03-30 15:49:28,808 | data_utils.py | line 241] - INFO: ****************************************************************************************************
[2024-03-30 15:49:28,808 | data_utils.py | line 242] - INFO: go => The size of trimmed / original pre_train set to parse: 3000 / 30000
[2024-03-30 15:49:33,354 | data_utils.py | line 433] - INFO:     File: ../../dataset/pre_train/go/train.jsonl, 2998 samples
[2024-03-30 15:49:33,354 | data_utils.py | line 435] - INFO:   go dataset size: 4544
[2024-03-30 15:49:33,354 | data_utils.py | line 387] - INFO:   Language: ruby
[2024-03-30 15:49:33,356 | data_utils.py | line 241] - INFO: ****************************************************************************************************
[2024-03-30 15:49:33,356 | data_utils.py | line 242] - INFO: ruby => The size of trimmed / original pre_train set to parse: 126 / 1261
[2024-03-30 15:49:34,483 | data_utils.py | line 433] - INFO:     File: ../../dataset/pre_train/ruby/test.jsonl, 127 samples
[2024-03-30 15:49:34,484 | data_utils.py | line 241] - INFO: ****************************************************************************************************
[2024-03-30 15:49:34,484 | data_utils.py | line 242] - INFO: ruby => The size of trimmed / original pre_train set to parse: 140 / 1400
[2024-03-30 15:49:35,745 | data_utils.py | line 433] - INFO:     File: ../../dataset/pre_train/ruby/valid.jsonl, 141 samples
[2024-03-30 15:49:35,771 | data_utils.py | line 241] - INFO: ****************************************************************************************************
[2024-03-30 15:49:35,771 | data_utils.py | line 242] - INFO: ruby => The size of trimmed / original pre_train set to parse: 2492 / 24927
[2024-03-30 15:49:58,006 | data_utils.py | line 433] - INFO:     File: ../../dataset/pre_train/ruby/train.jsonl, 2493 samples
[2024-03-30 15:49:58,006 | data_utils.py | line 435] - INFO:   ruby dataset size: 2761
[2024-03-30 15:49:58,007 | data_utils.py | line 387] - INFO:   Language: javascript
[2024-03-30 15:49:58,012 | data_utils.py | line 241] - INFO: ****************************************************************************************************
[2024-03-30 15:49:58,012 | data_utils.py | line 242] - INFO: javascript => The size of trimmed / original pre_train set to parse: 329 / 3291
[2024-03-30 15:49:59,261 | data_utils.py | line 433] - INFO:     File: ../../dataset/pre_train/javascript/test.jsonl, 296 samples
[2024-03-30 15:49:59,266 | data_utils.py | line 241] - INFO: ****************************************************************************************************
[2024-03-30 15:49:59,266 | data_utils.py | line 242] - INFO: javascript => The size of trimmed / original pre_train set to parse: 388 / 3885
[2024-03-30 15:50:00,737 | data_utils.py | line 433] - INFO:     File: ../../dataset/pre_train/javascript/valid.jsonl, 357 samples
[2024-03-30 15:50:00,817 | data_utils.py | line 241] - INFO: ****************************************************************************************************
[2024-03-30 15:50:00,818 | data_utils.py | line 242] - INFO: javascript => The size of trimmed / original pre_train set to parse: 5802 / 58025
[2024-03-30 15:50:19,101 | data_utils.py | line 433] - INFO:     File: ../../dataset/pre_train/javascript/train.jsonl, 4032 samples
[2024-03-30 15:50:19,101 | data_utils.py | line 435] - INFO:   javascript dataset size: 4685
[2024-03-30 15:50:19,210 | dataset.py | line 238] - INFO: Dataset saved to ../../dataset/dataset_saved/pre_train.pk
[2024-03-30 15:50:19,210 | pre_train.py | line 56] - INFO: The size of pre_training set: 28284
[2024-03-30 15:50:19,210 | pre_train.py | line 58] - INFO: The pre-train dataset is trimmed to subset due to the argument: pre_train_subset_ratio=0.1
[2024-03-30 15:50:19,211 | pre_train.py | line 61] - INFO: The size of trimmed pre-train set: 2828
[2024-03-30 15:50:19,211 | pre_train.py | line 69] - INFO: The size of trimmed pre-train set: 2828
[2024-03-30 15:50:19,211 | pre_train.py | line 71] - INFO: Datasets loaded and parsed successfully
[2024-03-30 15:50:19,211 | pre_train.py | line 82] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:50:19,211 | pre_train.py | line 84] - INFO: Loading vocabularies from files
[2024-03-30 15:50:19,268 | pre_train.py | line 114] - INFO: The size of code vocabulary: 50000
[2024-03-30 15:50:19,269 | pre_train.py | line 115] - INFO: The size of nl vocabulary: 30000
[2024-03-30 15:50:19,269 | pre_train.py | line 116] - INFO: The size of ast vocabulary: 297
[2024-03-30 15:50:19,269 | pre_train.py | line 117] - INFO: Vocabularies built successfully
[2024-03-30 15:50:19,269 | pre_train.py | line 122] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:50:19,269 | pre_train.py | line 123] - INFO: Building model
[2024-03-30 15:50:22,623 | pre_train.py | line 148] - INFO: Model trainable parameters: 262M
[2024-03-30 15:50:22,640 | pre_train.py | line 150] - DEBUG: Layer-wised trainable parameters:
+--------------------------------------------------------+--------------+----------+
| Layer Name                                             | Output Shape |  Param # |
+--------------------------------------------------------+--------------+----------+
| model.shared.weight                                    | [80297, 768] | 61668096 |
| model.encoder.embed_positions.weight                   |   [514, 768] |   394752 |
| model.encoder.layers.0.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.0.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.0.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.0.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.0.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.0.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.0.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.0.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.0.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.0.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.0.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.0.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.0.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.0.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.0.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.0.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.1.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.1.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.1.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.1.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.1.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.1.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.1.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.1.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.1.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.1.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.1.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.1.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.1.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.1.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.1.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.1.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.2.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.2.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.2.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.2.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.2.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.2.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.2.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.2.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.2.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.2.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.2.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.2.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.2.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.2.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.2.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.2.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.3.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.3.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.3.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.3.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.3.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.3.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.3.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.3.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.3.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.3.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.3.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.3.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.3.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.3.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.3.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.3.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.4.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.4.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.4.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.4.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.4.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.4.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.4.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.4.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.4.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.4.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.4.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.4.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.4.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.4.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.4.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.4.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.5.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.5.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.5.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.5.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.5.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.5.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.5.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.5.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.5.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.5.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.5.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.5.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.5.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.5.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.5.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.5.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.6.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.6.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.6.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.6.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.6.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.6.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.6.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.6.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.6.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.6.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.6.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.6.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.6.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.6.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.6.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.6.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.7.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.7.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.7.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.7.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.7.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.7.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.7.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.7.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.7.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.7.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.7.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.7.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.7.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.7.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.7.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.7.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.8.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.8.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.8.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.8.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.8.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.8.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.8.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.8.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.8.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.8.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.8.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.8.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.8.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.8.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.8.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.8.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.9.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.9.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.9.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.9.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.9.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.9.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.9.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.9.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.9.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.9.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.9.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.9.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.9.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.9.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.9.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.9.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.10.self_attn.k_proj.weight        |   [768, 768] |   589824 |
| model.encoder.layers.10.self_attn.k_proj.bias          |        [768] |      768 |
| model.encoder.layers.10.self_attn.v_proj.weight        |   [768, 768] |   589824 |
| model.encoder.layers.10.self_attn.v_proj.bias          |        [768] |      768 |
| model.encoder.layers.10.self_attn.q_proj.weight        |   [768, 768] |   589824 |
| model.encoder.layers.10.self_attn.q_proj.bias          |        [768] |      768 |
| model.encoder.layers.10.self_attn.out_proj.weight      |   [768, 768] |   589824 |
| model.encoder.layers.10.self_attn.out_proj.bias        |        [768] |      768 |
| model.encoder.layers.10.self_attn_layer_norm.weight    |        [768] |      768 |
| model.encoder.layers.10.self_attn_layer_norm.bias      |        [768] |      768 |
| model.encoder.layers.10.fc1.weight                     |  [3072, 768] |  2359296 |
| model.encoder.layers.10.fc1.bias                       |       [3072] |     3072 |
| model.encoder.layers.10.fc2.weight                     |  [768, 3072] |  2359296 |
| model.encoder.layers.10.fc2.bias                       |        [768] |      768 |
| model.encoder.layers.10.final_layer_norm.weight        |        [768] |      768 |
| model.encoder.layers.10.final_layer_norm.bias          |        [768] |      768 |
| model.encoder.layers.11.self_attn.k_proj.weight        |   [768, 768] |   589824 |
| model.encoder.layers.11.self_attn.k_proj.bias          |        [768] |      768 |
| model.encoder.layers.11.self_attn.v_proj.weight        |   [768, 768] |   589824 |
| model.encoder.layers.11.self_attn.v_proj.bias          |        [768] |      768 |
| model.encoder.layers.11.self_attn.q_proj.weight        |   [768, 768] |   589824 |
| model.encoder.layers.11.self_attn.q_proj.bias          |        [768] |      768 |
| model.encoder.layers.11.self_attn.out_proj.weight      |   [768, 768] |   589824 |
| model.encoder.layers.11.self_attn.out_proj.bias        |        [768] |      768 |
| model.encoder.layers.11.self_attn_layer_norm.weight    |        [768] |      768 |
| model.encoder.layers.11.self_attn_layer_norm.bias      |        [768] |      768 |
| model.encoder.layers.11.fc1.weight                     |  [3072, 768] |  2359296 |
| model.encoder.layers.11.fc1.bias                       |       [3072] |     3072 |
| model.encoder.layers.11.fc2.weight                     |  [768, 3072] |  2359296 |
| model.encoder.layers.11.fc2.bias                       |        [768] |      768 |
| model.encoder.layers.11.final_layer_norm.weight        |        [768] |      768 |
| model.encoder.layers.11.final_layer_norm.bias          |        [768] |      768 |
| model.encoder.layernorm_embedding.weight               |        [768] |      768 |
| model.encoder.layernorm_embedding.bias                 |        [768] |      768 |
| model.decoder.embed_positions.weight                   |   [514, 768] |   394752 |
| model.decoder.layers.0.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.0.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.0.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.0.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.0.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.0.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.0.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.0.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.0.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.0.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.0.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.0.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.0.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.0.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.0.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.0.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.0.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.0.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.0.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.0.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.0.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.0.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.0.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.0.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.0.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.0.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.1.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.1.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.1.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.1.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.1.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.1.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.1.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.1.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.1.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.1.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.1.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.1.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.1.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.1.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.1.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.1.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.1.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.1.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.1.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.1.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.1.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.1.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.1.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.1.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.1.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.1.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.2.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.2.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.2.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.2.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.2.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.2.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.2.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.2.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.2.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.2.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.2.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.2.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.2.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.2.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.2.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.2.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.2.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.2.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.2.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.2.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.2.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.2.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.2.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.2.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.2.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.2.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.3.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.3.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.3.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.3.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.3.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.3.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.3.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.3.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.3.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.3.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.3.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.3.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.3.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.3.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.3.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.3.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.3.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.3.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.3.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.3.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.3.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.3.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.3.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.3.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.3.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.3.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.4.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.4.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.4.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.4.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.4.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.4.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.4.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.4.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.4.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.4.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.4.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.4.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.4.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.4.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.4.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.4.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.4.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.4.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.4.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.4.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.4.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.4.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.4.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.4.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.4.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.4.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.5.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.5.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.5.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.5.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.5.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.5.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.5.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.5.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.5.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.5.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.5.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.5.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.5.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.5.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.5.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.5.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.5.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.5.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.5.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.5.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.5.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.5.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.5.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.5.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.5.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.5.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.6.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.6.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.6.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.6.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.6.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.6.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.6.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.6.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.6.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.6.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.6.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.6.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.6.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.6.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.6.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.6.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.6.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.6.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.6.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.6.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.6.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.6.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.6.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.6.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.6.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.6.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.7.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.7.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.7.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.7.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.7.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.7.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.7.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.7.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.7.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.7.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.7.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.7.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.7.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.7.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.7.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.7.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.7.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.7.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.7.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.7.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.7.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.7.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.7.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.7.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.7.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.7.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.8.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.8.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.8.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.8.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.8.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.8.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.8.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.8.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.8.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.8.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.8.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.8.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.8.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.8.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.8.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.8.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.8.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.8.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.8.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.8.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.8.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.8.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.8.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.8.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.8.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.8.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.9.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.9.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.9.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.9.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.9.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.9.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.9.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.9.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.9.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.9.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.9.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.9.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.9.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.9.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.9.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.9.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.9.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.9.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.9.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.9.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.9.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.9.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.9.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.9.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.9.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.9.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.10.self_attn.k_proj.weight        |   [768, 768] |   589824 |
| model.decoder.layers.10.self_attn.k_proj.bias          |        [768] |      768 |
| model.decoder.layers.10.self_attn.v_proj.weight        |   [768, 768] |   589824 |
| model.decoder.layers.10.self_attn.v_proj.bias          |        [768] |      768 |
| model.decoder.layers.10.self_attn.q_proj.weight        |   [768, 768] |   589824 |
| model.decoder.layers.10.self_attn.q_proj.bias          |        [768] |      768 |
| model.decoder.layers.10.self_attn.out_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.10.self_attn.out_proj.bias        |        [768] |      768 |
| model.decoder.layers.10.self_attn_layer_norm.weight    |        [768] |      768 |
| model.decoder.layers.10.self_attn_layer_norm.bias      |        [768] |      768 |
| model.decoder.layers.10.encoder_attn.k_proj.weight     |   [768, 768] |   589824 |
| model.decoder.layers.10.encoder_attn.k_proj.bias       |        [768] |      768 |
| model.decoder.layers.10.encoder_attn.v_proj.weight     |   [768, 768] |   589824 |
| model.decoder.layers.10.encoder_attn.v_proj.bias       |        [768] |      768 |
| model.decoder.layers.10.encoder_attn.q_proj.weight     |   [768, 768] |   589824 |
| model.decoder.layers.10.encoder_attn.q_proj.bias       |        [768] |      768 |
| model.decoder.layers.10.encoder_attn.out_proj.weight   |   [768, 768] |   589824 |
| model.decoder.layers.10.encoder_attn.out_proj.bias     |        [768] |      768 |
| model.decoder.layers.10.encoder_attn_layer_norm.weight |        [768] |      768 |
| model.decoder.layers.10.encoder_attn_layer_norm.bias   |        [768] |      768 |
| model.decoder.layers.10.fc1.weight                     |  [3072, 768] |  2359296 |
| model.decoder.layers.10.fc1.bias                       |       [3072] |     3072 |
| model.decoder.layers.10.fc2.weight                     |  [768, 3072] |  2359296 |
| model.decoder.layers.10.fc2.bias                       |        [768] |      768 |
| model.decoder.layers.10.final_layer_norm.weight        |        [768] |      768 |
| model.decoder.layers.10.final_layer_norm.bias          |        [768] |      768 |
| model.decoder.layers.11.self_attn.k_proj.weight        |   [768, 768] |   589824 |
| model.decoder.layers.11.self_attn.k_proj.bias          |        [768] |      768 |
| model.decoder.layers.11.self_attn.v_proj.weight        |   [768, 768] |   589824 |
| model.decoder.layers.11.self_attn.v_proj.bias          |        [768] |      768 |
| model.decoder.layers.11.self_attn.q_proj.weight        |   [768, 768] |   589824 |
| model.decoder.layers.11.self_attn.q_proj.bias          |        [768] |      768 |
| model.decoder.layers.11.self_attn.out_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.11.self_attn.out_proj.bias        |        [768] |      768 |
| model.decoder.layers.11.self_attn_layer_norm.weight    |        [768] |      768 |
| model.decoder.layers.11.self_attn_layer_norm.bias      |        [768] |      768 |
| model.decoder.layers.11.encoder_attn.k_proj.weight     |   [768, 768] |   589824 |
| model.decoder.layers.11.encoder_attn.k_proj.bias       |        [768] |      768 |
| model.decoder.layers.11.encoder_attn.v_proj.weight     |   [768, 768] |   589824 |
| model.decoder.layers.11.encoder_attn.v_proj.bias       |        [768] |      768 |
| model.decoder.layers.11.encoder_attn.q_proj.weight     |   [768, 768] |   589824 |
| model.decoder.layers.11.encoder_attn.q_proj.bias       |        [768] |      768 |
| model.decoder.layers.11.encoder_attn.out_proj.weight   |   [768, 768] |   589824 |
| model.decoder.layers.11.encoder_attn.out_proj.bias     |        [768] |      768 |
| model.decoder.layers.11.encoder_attn_layer_norm.weight |        [768] |      768 |
| model.decoder.layers.11.encoder_attn_layer_norm.bias   |        [768] |      768 |
| model.decoder.layers.11.fc1.weight                     |  [3072, 768] |  2359296 |
| model.decoder.layers.11.fc1.bias                       |       [3072] |     3072 |
| model.decoder.layers.11.fc2.weight                     |  [768, 3072] |  2359296 |
| model.decoder.layers.11.fc2.bias                       |        [768] |      768 |
| model.decoder.layers.11.final_layer_norm.weight        |        [768] |      768 |
| model.decoder.layers.11.final_layer_norm.bias          |        [768] |      768 |
| model.decoder.layernorm_embedding.weight               |        [768] |      768 |
| model.decoder.layernorm_embedding.bias                 |        [768] |      768 |
| classification_head.dense.weight                       |   [768, 768] |   589824 |
| classification_head.dense.bias                         |        [768] |      768 |
| classification_head.out_proj.weight                    |     [2, 768] |     1536 |
| classification_head.out_proj.bias                      |          [2] |        2 |
+--------------------------------------------------------+--------------+----------+
[2024-03-30 15:50:22,640 | pre_train.py | line 151] - INFO: Model built successfully
[2024-03-30 15:50:22,640 | pre_train.py | line 157] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:50:22,640 | pre_train.py | line 158] - INFO: Pre-training task: CAP
[2024-03-30 15:50:22,640 | pre_train.py | line 167] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:50:22,640 | bart.py | line 41] - INFO: BART mode switched to bart_gen
[2024-03-30 15:50:22,641 | pre_train.py | line 173] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:50:22,641 | pre_train.py | line 174] - INFO: Initializing the running configurations
[2024-03-30 15:50:22,852 | pre_train.py | line 216] - INFO: Running configurations initialized successfully
[2024-03-30 15:50:22,852 | pre_train.py | line 221] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:50:22,852 | pre_train.py | line 222] - INFO: Start pre-training task: cap
[2024-03-30 15:50:22,944 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:50:22,944 | callbacks.py | line 28] - DEBUG: Start epoch 0
[2024-03-30 15:50:55,358 | callbacks.py | line 38] - DEBUG: Epoch 0.0 / step 177 finished, time: 32.41s
[2024-03-30 15:50:55,358 | callbacks.py | line 41] - DEBUG: learning rate: 8.8e-06
[2024-03-30 15:50:55,375 | pre_train.py | line 224] - INFO: Pre-training task cap finished
[2024-03-30 15:50:57,030 | pre_train.py | line 157] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:50:57,030 | pre_train.py | line 158] - INFO: Pre-training task: MASS
[2024-03-30 15:50:57,030 | pre_train.py | line 233] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:50:57,030 | bart.py | line 41] - INFO: BART mode switched to bart_gen
[2024-03-30 15:50:57,030 | pre_train.py | line 239] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:50:57,031 | pre_train.py | line 240] - INFO: Initializing the running configurations
[2024-03-30 15:50:57,035 | pre_train.py | line 278] - INFO: Running configurations initialized successfully
[2024-03-30 15:50:57,035 | pre_train.py | line 283] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:50:57,035 | pre_train.py | line 284] - INFO: Start pre-training task: mass
[2024-03-30 15:50:57,035 | pre_train.py | line 286] - INFO: Device: cuda:0
[2024-03-30 15:50:57,282 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:50:57,283 | callbacks.py | line 28] - DEBUG: Start epoch 0
[2024-03-30 15:51:19,027 | callbacks.py | line 38] - DEBUG: Epoch 0.0 / step 177 finished, time: 21.74s
[2024-03-30 15:51:19,027 | callbacks.py | line 41] - DEBUG: learning rate: 8.75e-06
[2024-03-30 15:51:19,044 | pre_train.py | line 288] - INFO: Pre-training task mass finished
[2024-03-30 15:51:20,706 | pre_train.py | line 157] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:51:20,706 | pre_train.py | line 158] - INFO: Pre-training task: MNG
[2024-03-30 15:51:20,706 | pre_train.py | line 293] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:51:20,706 | bart.py | line 41] - INFO: BART mode switched to bart_gen
[2024-03-30 15:51:20,706 | pre_train.py | line 298] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:51:20,706 | pre_train.py | line 299] - INFO: Initializing the running configurations
[2024-03-30 15:51:20,710 | pre_train.py | line 337] - INFO: Running configurations initialized successfully
[2024-03-30 15:51:20,710 | pre_train.py | line 342] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:51:20,710 | pre_train.py | line 343] - INFO: Start pre-training task: mng
[2024-03-30 15:51:20,918 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:51:20,918 | callbacks.py | line 28] - DEBUG: Start epoch 0
[2024-03-30 15:51:39,942 | callbacks.py | line 38] - DEBUG: Epoch 0.0 / step 177 finished, time: 19.02s
[2024-03-30 15:51:39,942 | callbacks.py | line 41] - DEBUG: learning rate: 8.75e-06
[2024-03-30 15:51:39,942 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:51:39,943 | callbacks.py | line 28] - DEBUG: Start epoch 1.0
[2024-03-30 15:51:59,057 | callbacks.py | line 38] - DEBUG: Epoch 1.0 / step 354 finished, time: 19.11s
[2024-03-30 15:51:59,057 | callbacks.py | line 41] - DEBUG: learning rate: 1.76e-05
[2024-03-30 15:51:59,057 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:51:59,057 | callbacks.py | line 28] - DEBUG: Start epoch 2.0
[2024-03-30 15:52:18,094 | callbacks.py | line 38] - DEBUG: Epoch 2.0 / step 531 finished, time: 19.04s
[2024-03-30 15:52:18,094 | callbacks.py | line 41] - DEBUG: learning rate: 2.6450000000000003e-05
[2024-03-30 15:52:18,094 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:52:18,094 | callbacks.py | line 28] - DEBUG: Start epoch 3.0
[2024-03-30 15:52:37,141 | callbacks.py | line 38] - DEBUG: Epoch 3.0 / step 708 finished, time: 19.05s
[2024-03-30 15:52:37,141 | callbacks.py | line 41] - DEBUG: learning rate: 3.53e-05
[2024-03-30 15:52:37,141 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:52:37,141 | callbacks.py | line 28] - DEBUG: Start epoch 4.0
[2024-03-30 15:52:56,202 | callbacks.py | line 38] - DEBUG: Epoch 4.0 / step 885 finished, time: 19.06s
[2024-03-30 15:52:56,202 | callbacks.py | line 41] - DEBUG: learning rate: 4.415e-05
[2024-03-30 15:52:56,202 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:52:56,202 | callbacks.py | line 28] - DEBUG: Start epoch 5.0
[2024-03-30 15:53:15,083 | callbacks.py | line 38] - DEBUG: Epoch 5.0 / step 1062 finished, time: 18.88s
[2024-03-30 15:53:15,083 | callbacks.py | line 41] - DEBUG: learning rate: 4.9303944315545246e-05
[2024-03-30 15:53:15,083 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:53:15,083 | callbacks.py | line 28] - DEBUG: Start epoch 6.0
[2024-03-30 15:53:34,059 | callbacks.py | line 38] - DEBUG: Epoch 6.0 / step 1239 finished, time: 18.98s
[2024-03-30 15:53:34,059 | callbacks.py | line 41] - DEBUG: learning rate: 4.7250580046403714e-05
[2024-03-30 15:53:34,059 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:53:34,059 | callbacks.py | line 28] - DEBUG: Start epoch 7.0
[2024-03-30 15:53:53,251 | callbacks.py | line 38] - DEBUG: Epoch 7.0 / step 1416 finished, time: 19.19s
[2024-03-30 15:53:53,251 | callbacks.py | line 41] - DEBUG: learning rate: 4.519721577726218e-05
[2024-03-30 15:53:53,251 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:53:53,251 | callbacks.py | line 28] - DEBUG: Start epoch 8.0
[2024-03-30 15:54:12,312 | callbacks.py | line 38] - DEBUG: Epoch 8.0 / step 1593 finished, time: 19.06s
[2024-03-30 15:54:12,312 | callbacks.py | line 41] - DEBUG: learning rate: 4.314385150812065e-05
[2024-03-30 15:54:12,312 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:54:12,312 | callbacks.py | line 28] - DEBUG: Start epoch 9.0
[2024-03-30 15:54:31,366 | callbacks.py | line 38] - DEBUG: Epoch 9.0 / step 1770 finished, time: 19.05s
[2024-03-30 15:54:31,366 | callbacks.py | line 41] - DEBUG: learning rate: 4.109048723897912e-05
[2024-03-30 15:54:31,366 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:54:31,366 | callbacks.py | line 28] - DEBUG: Start epoch 10.0
[2024-03-30 15:54:50,430 | callbacks.py | line 38] - DEBUG: Epoch 10.0 / step 1947 finished, time: 19.06s
[2024-03-30 15:54:50,430 | callbacks.py | line 41] - DEBUG: learning rate: 3.9037122969837586e-05
[2024-03-30 15:54:50,430 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:54:50,430 | callbacks.py | line 28] - DEBUG: Start epoch 11.0
[2024-03-30 15:55:09,563 | callbacks.py | line 38] - DEBUG: Epoch 11.0 / step 2124 finished, time: 19.13s
[2024-03-30 15:55:09,563 | callbacks.py | line 41] - DEBUG: learning rate: 3.698375870069606e-05
[2024-03-30 15:55:09,563 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:55:09,563 | callbacks.py | line 28] - DEBUG: Start epoch 12.0
[2024-03-30 15:55:28,613 | callbacks.py | line 38] - DEBUG: Epoch 12.0 / step 2301 finished, time: 19.05s
[2024-03-30 15:55:28,614 | callbacks.py | line 41] - DEBUG: learning rate: 3.493039443155452e-05
[2024-03-30 15:55:28,614 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:55:28,614 | callbacks.py | line 28] - DEBUG: Start epoch 13.0
[2024-03-30 15:55:47,740 | callbacks.py | line 38] - DEBUG: Epoch 13.0 / step 2478 finished, time: 19.13s
[2024-03-30 15:55:47,740 | callbacks.py | line 41] - DEBUG: learning rate: 3.2877030162413e-05
[2024-03-30 15:55:47,740 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:55:47,740 | callbacks.py | line 28] - DEBUG: Start epoch 14.0
[2024-03-30 15:56:06,793 | callbacks.py | line 38] - DEBUG: Epoch 14.0 / step 2655 finished, time: 19.05s
[2024-03-30 15:56:06,793 | callbacks.py | line 41] - DEBUG: learning rate: 3.0823665893271465e-05
[2024-03-30 15:56:06,793 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:56:06,793 | callbacks.py | line 28] - DEBUG: Start epoch 15.0
[2024-03-30 15:56:25,845 | callbacks.py | line 38] - DEBUG: Epoch 15.0 / step 2832 finished, time: 19.05s
[2024-03-30 15:56:25,846 | callbacks.py | line 41] - DEBUG: learning rate: 2.877030162412993e-05
[2024-03-30 15:56:25,846 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:56:25,846 | callbacks.py | line 28] - DEBUG: Start epoch 16.0
[2024-03-30 15:56:44,922 | callbacks.py | line 38] - DEBUG: Epoch 16.0 / step 3009 finished, time: 19.08s
[2024-03-30 15:56:44,922 | callbacks.py | line 41] - DEBUG: learning rate: 2.6716937354988404e-05
[2024-03-30 15:56:44,922 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:56:44,922 | callbacks.py | line 28] - DEBUG: Start epoch 17.0
[2024-03-30 15:57:04,068 | callbacks.py | line 38] - DEBUG: Epoch 17.0 / step 3186 finished, time: 19.15s
[2024-03-30 15:57:04,068 | callbacks.py | line 41] - DEBUG: learning rate: 2.466357308584687e-05
[2024-03-30 15:57:04,068 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:57:04,068 | callbacks.py | line 28] - DEBUG: Start epoch 18.0
[2024-03-30 15:57:23,117 | callbacks.py | line 38] - DEBUG: Epoch 18.0 / step 3363 finished, time: 19.05s
[2024-03-30 15:57:23,117 | callbacks.py | line 41] - DEBUG: learning rate: 2.261020881670534e-05
[2024-03-30 15:57:23,117 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:57:23,117 | callbacks.py | line 28] - DEBUG: Start epoch 19.0
[2024-03-30 15:57:42,245 | callbacks.py | line 38] - DEBUG: Epoch 19.0 / step 3540 finished, time: 19.13s
[2024-03-30 15:57:42,245 | callbacks.py | line 41] - DEBUG: learning rate: 2.0556844547563805e-05
[2024-03-30 15:57:42,245 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:57:42,245 | callbacks.py | line 28] - DEBUG: Start epoch 20.0
[2024-03-30 15:58:01,019 | callbacks.py | line 38] - DEBUG: Epoch 20.0 / step 3717 finished, time: 18.77s
[2024-03-30 15:58:01,019 | callbacks.py | line 41] - DEBUG: learning rate: 1.8503480278422276e-05
[2024-03-30 15:58:01,019 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:58:01,019 | callbacks.py | line 28] - DEBUG: Start epoch 21.0
[2024-03-30 15:58:19,779 | callbacks.py | line 38] - DEBUG: Epoch 21.0 / step 3894 finished, time: 18.76s
[2024-03-30 15:58:19,779 | callbacks.py | line 41] - DEBUG: learning rate: 1.6450116009280744e-05
[2024-03-30 15:58:19,779 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:58:19,779 | callbacks.py | line 28] - DEBUG: Start epoch 22.0
[2024-03-30 15:58:38,548 | callbacks.py | line 38] - DEBUG: Epoch 22.0 / step 4071 finished, time: 18.77s
[2024-03-30 15:58:38,548 | callbacks.py | line 41] - DEBUG: learning rate: 1.439675174013921e-05
[2024-03-30 15:58:38,548 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:58:38,548 | callbacks.py | line 28] - DEBUG: Start epoch 23.0
[2024-03-30 15:58:57,391 | callbacks.py | line 38] - DEBUG: Epoch 23.0 / step 4248 finished, time: 18.84s
[2024-03-30 15:58:57,391 | callbacks.py | line 41] - DEBUG: learning rate: 1.234338747099768e-05
[2024-03-30 15:58:57,391 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:58:57,391 | callbacks.py | line 28] - DEBUG: Start epoch 24.0
[2024-03-30 15:59:16,155 | callbacks.py | line 38] - DEBUG: Epoch 24.0 / step 4425 finished, time: 18.76s
[2024-03-30 15:59:16,155 | callbacks.py | line 41] - DEBUG: learning rate: 1.0290023201856148e-05
[2024-03-30 15:59:16,156 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:59:16,156 | callbacks.py | line 28] - DEBUG: Start epoch 25.0
[2024-03-30 15:59:34,998 | callbacks.py | line 38] - DEBUG: Epoch 25.0 / step 4602 finished, time: 18.84s
[2024-03-30 15:59:34,998 | callbacks.py | line 41] - DEBUG: learning rate: 8.236658932714618e-06
[2024-03-30 15:59:34,998 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:59:34,998 | callbacks.py | line 28] - DEBUG: Start epoch 26.0
[2024-03-30 15:59:53,757 | callbacks.py | line 38] - DEBUG: Epoch 26.0 / step 4779 finished, time: 18.76s
[2024-03-30 15:59:53,757 | callbacks.py | line 41] - DEBUG: learning rate: 6.183294663573086e-06
[2024-03-30 15:59:53,758 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 15:59:53,758 | callbacks.py | line 28] - DEBUG: Start epoch 27.0
[2024-03-30 16:00:12,529 | callbacks.py | line 38] - DEBUG: Epoch 27.0 / step 4956 finished, time: 18.77s
[2024-03-30 16:00:12,529 | callbacks.py | line 41] - DEBUG: learning rate: 4.129930394431555e-06
[2024-03-30 16:00:12,529 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 16:00:12,529 | callbacks.py | line 28] - DEBUG: Start epoch 28.0
[2024-03-30 16:00:31,588 | callbacks.py | line 38] - DEBUG: Epoch 28.0 / step 5133 finished, time: 19.06s
[2024-03-30 16:00:31,588 | callbacks.py | line 41] - DEBUG: learning rate: 2.0765661252900232e-06
[2024-03-30 16:00:31,588 | callbacks.py | line 27] - DEBUG: ----------------------------------------------------------------------------------------------------
[2024-03-30 16:00:31,588 | callbacks.py | line 28] - DEBUG: Start epoch 29.0
[2024-03-30 16:00:50,741 | callbacks.py | line 38] - DEBUG: Epoch 29.0 / step 5310 finished, time: 19.15s
[2024-03-30 16:00:50,741 | callbacks.py | line 41] - DEBUG: learning rate: 2.3201856148491882e-08
[2024-03-30 16:00:50,758 | pre_train.py | line 345] - INFO: Pre-training task mng finished
[2024-03-30 16:00:52,405 | pre_train.py | line 348] - INFO: Pre-training finished
[2024-03-30 16:00:52,405 | train.py | line 52] - INFO: ****************************************************************************************************
[2024-03-30 16:00:52,405 | train.py | line 54] - INFO: Fine-tuning from pre-trained model and vocab
[2024-03-30 16:00:52,405 | search.py | line 43] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 16:00:52,405 | search.py | line 44] - INFO: Code search on language: java
[2024-03-30 16:00:52,406 | search.py | line 47] - INFO: Distributed environment: NO
Num processes: 1
Process index: 0
Local process index: 0
Device: cuda

Mixed precision type: fp16

[2024-03-30 16:00:52,406 | search.py | line 51] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 16:00:52,406 | search.py | line 52] - INFO: Loading datasets
[2024-03-30 16:00:52,406 | dataset.py | line 286] - INFO: Removing the existing file: ../../dataset/dataset_saved/fine_tune.search.java.codebase.pk
[2024-03-30 16:00:52,406 | dataset.py | line 58] - INFO:   Loading codebase set
[2024-03-30 16:00:52,450 | data_utils.py | line 775] - INFO: ****************************************************************************************************
[2024-03-30 16:00:52,450 | data_utils.py | line 776] - INFO: java => The size of trimmed / original fine tunning codebase set to parse: 403 / 40347
[2024-03-30 16:00:52,450 | data_utils.py | line 780] - INFO:   File: ../../dataset/fine_tune/search/java/codebase.jsonl
[2024-03-30 16:00:53,620 | dataset.py | line 238] - INFO: Dataset saved to ../../dataset/dataset_saved/fine_tune.search.java.codebase.pk
[2024-03-30 16:00:53,620 | search.py | line 61] - INFO: The size of codebase set: 404
[2024-03-30 16:00:53,620 | dataset.py | line 286] - INFO: Removing the existing file: ../../dataset/dataset_saved/fine_tune.search.java.train.pk
[2024-03-30 16:00:53,620 | dataset.py | line 58] - INFO:   Loading train set
[2024-03-30 16:00:53,833 | data_utils.py | line 775] - INFO: ****************************************************************************************************
[2024-03-30 16:00:53,833 | data_utils.py | line 776] - INFO: java => The size of trimmed / original fine tunning train set to parse: 164 / 164923
[2024-03-30 16:00:53,833 | data_utils.py | line 780] - INFO:   File: ../../dataset/fine_tune/search/java/train.jsonl
[2024-03-30 16:00:54,534 | dataset.py | line 238] - INFO: Dataset saved to ../../dataset/dataset_saved/fine_tune.search.java.train.pk
[2024-03-30 16:00:54,534 | search.py | line 61] - INFO: The size of train set: 165
[2024-03-30 16:00:54,534 | dataset.py | line 286] - INFO: Removing the existing file: ../../dataset/dataset_saved/fine_tune.search.java.valid.pk
[2024-03-30 16:00:54,534 | dataset.py | line 58] - INFO:   Loading valid set
[2024-03-30 16:00:54,536 | data_utils.py | line 775] - INFO: ****************************************************************************************************
[2024-03-30 16:00:54,536 | data_utils.py | line 776] - INFO: java => The size of trimmed / original fine tunning valid set to parse: 518 / 5183
[2024-03-30 16:00:54,536 | data_utils.py | line 780] - INFO:   File: ../../dataset/fine_tune/search/java/valid.jsonl
[2024-03-30 16:00:54,554 | dataset.py | line 238] - INFO: Dataset saved to ../../dataset/dataset_saved/fine_tune.search.java.valid.pk
[2024-03-30 16:00:54,554 | search.py | line 61] - INFO: The size of valid set: 516
[2024-03-30 16:00:54,554 | dataset.py | line 286] - INFO: Removing the existing file: ../../dataset/dataset_saved/fine_tune.search.java.test.pk
[2024-03-30 16:00:54,554 | dataset.py | line 58] - INFO:   Loading test set
[2024-03-30 16:00:54,558 | data_utils.py | line 775] - INFO: ****************************************************************************************************
[2024-03-30 16:00:54,558 | data_utils.py | line 776] - INFO: java => The size of trimmed / original fine tunning test set to parse: 109 / 10955
[2024-03-30 16:00:54,558 | data_utils.py | line 780] - INFO:   File: ../../dataset/fine_tune/search/java/test.jsonl
[2024-03-30 16:00:54,567 | dataset.py | line 238] - INFO: Dataset saved to ../../dataset/dataset_saved/fine_tune.search.java.test.pk
[2024-03-30 16:00:54,567 | search.py | line 61] - INFO: The size of test set: 110
[2024-03-30 16:00:54,568 | search.py | line 81] - INFO: Datasets loaded successfully
[2024-03-30 16:00:54,568 | search.py | line 86] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 16:00:54,568 | search.py | line 89] - INFO: Vocabularies are passed through parameter
[2024-03-30 16:00:54,574 | search.py | line 120] - INFO: The size of code vocabulary: 50000
[2024-03-30 16:00:54,576 | search.py | line 121] - INFO: The size of nl vocabulary: 30000
[2024-03-30 16:00:54,577 | search.py | line 122] - INFO: The size of ast vocabulary: 297
[2024-03-30 16:00:54,577 | search.py | line 123] - INFO: Vocabularies built successfully
[2024-03-30 16:00:54,577 | search.py | line 128] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 16:00:54,577 | search.py | line 131] - INFO: Model is passed through parameter
[2024-03-30 16:00:54,577 | bart.py | line 41] - INFO: BART mode switched to bart_gen
[2024-03-30 16:00:54,578 | search.py | line 165] - INFO: Trainable parameters: 262M
[2024-03-30 16:00:54,595 | search.py | line 167] - DEBUG: Layer-wised trainable parameters:
+--------------------------------------------------------+--------------+----------+
| Layer Name                                             | Output Shape |  Param # |
+--------------------------------------------------------+--------------+----------+
| model.shared.weight                                    | [80297, 768] | 61668096 |
| model.encoder.embed_positions.weight                   |   [514, 768] |   394752 |
| model.encoder.layers.0.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.0.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.0.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.0.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.0.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.0.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.0.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.0.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.0.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.0.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.0.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.0.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.0.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.0.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.0.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.0.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.1.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.1.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.1.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.1.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.1.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.1.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.1.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.1.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.1.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.1.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.1.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.1.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.1.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.1.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.1.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.1.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.2.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.2.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.2.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.2.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.2.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.2.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.2.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.2.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.2.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.2.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.2.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.2.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.2.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.2.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.2.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.2.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.3.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.3.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.3.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.3.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.3.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.3.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.3.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.3.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.3.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.3.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.3.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.3.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.3.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.3.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.3.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.3.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.4.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.4.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.4.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.4.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.4.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.4.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.4.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.4.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.4.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.4.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.4.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.4.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.4.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.4.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.4.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.4.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.5.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.5.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.5.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.5.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.5.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.5.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.5.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.5.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.5.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.5.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.5.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.5.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.5.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.5.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.5.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.5.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.6.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.6.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.6.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.6.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.6.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.6.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.6.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.6.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.6.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.6.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.6.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.6.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.6.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.6.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.6.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.6.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.7.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.7.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.7.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.7.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.7.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.7.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.7.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.7.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.7.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.7.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.7.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.7.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.7.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.7.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.7.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.7.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.8.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.8.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.8.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.8.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.8.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.8.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.8.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.8.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.8.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.8.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.8.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.8.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.8.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.8.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.8.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.8.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.9.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.9.self_attn.k_proj.bias           |        [768] |      768 |
| model.encoder.layers.9.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.9.self_attn.v_proj.bias           |        [768] |      768 |
| model.encoder.layers.9.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.encoder.layers.9.self_attn.q_proj.bias           |        [768] |      768 |
| model.encoder.layers.9.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.encoder.layers.9.self_attn.out_proj.bias         |        [768] |      768 |
| model.encoder.layers.9.self_attn_layer_norm.weight     |        [768] |      768 |
| model.encoder.layers.9.self_attn_layer_norm.bias       |        [768] |      768 |
| model.encoder.layers.9.fc1.weight                      |  [3072, 768] |  2359296 |
| model.encoder.layers.9.fc1.bias                        |       [3072] |     3072 |
| model.encoder.layers.9.fc2.weight                      |  [768, 3072] |  2359296 |
| model.encoder.layers.9.fc2.bias                        |        [768] |      768 |
| model.encoder.layers.9.final_layer_norm.weight         |        [768] |      768 |
| model.encoder.layers.9.final_layer_norm.bias           |        [768] |      768 |
| model.encoder.layers.10.self_attn.k_proj.weight        |   [768, 768] |   589824 |
| model.encoder.layers.10.self_attn.k_proj.bias          |        [768] |      768 |
| model.encoder.layers.10.self_attn.v_proj.weight        |   [768, 768] |   589824 |
| model.encoder.layers.10.self_attn.v_proj.bias          |        [768] |      768 |
| model.encoder.layers.10.self_attn.q_proj.weight        |   [768, 768] |   589824 |
| model.encoder.layers.10.self_attn.q_proj.bias          |        [768] |      768 |
| model.encoder.layers.10.self_attn.out_proj.weight      |   [768, 768] |   589824 |
| model.encoder.layers.10.self_attn.out_proj.bias        |        [768] |      768 |
| model.encoder.layers.10.self_attn_layer_norm.weight    |        [768] |      768 |
| model.encoder.layers.10.self_attn_layer_norm.bias      |        [768] |      768 |
| model.encoder.layers.10.fc1.weight                     |  [3072, 768] |  2359296 |
| model.encoder.layers.10.fc1.bias                       |       [3072] |     3072 |
| model.encoder.layers.10.fc2.weight                     |  [768, 3072] |  2359296 |
| model.encoder.layers.10.fc2.bias                       |        [768] |      768 |
| model.encoder.layers.10.final_layer_norm.weight        |        [768] |      768 |
| model.encoder.layers.10.final_layer_norm.bias          |        [768] |      768 |
| model.encoder.layers.11.self_attn.k_proj.weight        |   [768, 768] |   589824 |
| model.encoder.layers.11.self_attn.k_proj.bias          |        [768] |      768 |
| model.encoder.layers.11.self_attn.v_proj.weight        |   [768, 768] |   589824 |
| model.encoder.layers.11.self_attn.v_proj.bias          |        [768] |      768 |
| model.encoder.layers.11.self_attn.q_proj.weight        |   [768, 768] |   589824 |
| model.encoder.layers.11.self_attn.q_proj.bias          |        [768] |      768 |
| model.encoder.layers.11.self_attn.out_proj.weight      |   [768, 768] |   589824 |
| model.encoder.layers.11.self_attn.out_proj.bias        |        [768] |      768 |
| model.encoder.layers.11.self_attn_layer_norm.weight    |        [768] |      768 |
| model.encoder.layers.11.self_attn_layer_norm.bias      |        [768] |      768 |
| model.encoder.layers.11.fc1.weight                     |  [3072, 768] |  2359296 |
| model.encoder.layers.11.fc1.bias                       |       [3072] |     3072 |
| model.encoder.layers.11.fc2.weight                     |  [768, 3072] |  2359296 |
| model.encoder.layers.11.fc2.bias                       |        [768] |      768 |
| model.encoder.layers.11.final_layer_norm.weight        |        [768] |      768 |
| model.encoder.layers.11.final_layer_norm.bias          |        [768] |      768 |
| model.encoder.layernorm_embedding.weight               |        [768] |      768 |
| model.encoder.layernorm_embedding.bias                 |        [768] |      768 |
| model.decoder.embed_positions.weight                   |   [514, 768] |   394752 |
| model.decoder.layers.0.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.0.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.0.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.0.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.0.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.0.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.0.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.0.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.0.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.0.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.0.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.0.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.0.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.0.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.0.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.0.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.0.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.0.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.0.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.0.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.0.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.0.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.0.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.0.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.0.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.0.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.1.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.1.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.1.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.1.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.1.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.1.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.1.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.1.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.1.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.1.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.1.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.1.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.1.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.1.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.1.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.1.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.1.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.1.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.1.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.1.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.1.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.1.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.1.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.1.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.1.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.1.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.2.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.2.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.2.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.2.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.2.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.2.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.2.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.2.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.2.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.2.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.2.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.2.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.2.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.2.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.2.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.2.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.2.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.2.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.2.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.2.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.2.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.2.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.2.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.2.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.2.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.2.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.3.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.3.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.3.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.3.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.3.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.3.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.3.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.3.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.3.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.3.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.3.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.3.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.3.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.3.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.3.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.3.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.3.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.3.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.3.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.3.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.3.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.3.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.3.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.3.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.3.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.3.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.4.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.4.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.4.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.4.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.4.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.4.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.4.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.4.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.4.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.4.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.4.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.4.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.4.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.4.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.4.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.4.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.4.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.4.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.4.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.4.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.4.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.4.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.4.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.4.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.4.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.4.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.5.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.5.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.5.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.5.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.5.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.5.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.5.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.5.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.5.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.5.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.5.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.5.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.5.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.5.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.5.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.5.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.5.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.5.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.5.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.5.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.5.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.5.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.5.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.5.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.5.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.5.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.6.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.6.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.6.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.6.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.6.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.6.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.6.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.6.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.6.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.6.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.6.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.6.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.6.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.6.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.6.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.6.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.6.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.6.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.6.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.6.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.6.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.6.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.6.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.6.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.6.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.6.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.7.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.7.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.7.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.7.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.7.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.7.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.7.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.7.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.7.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.7.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.7.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.7.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.7.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.7.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.7.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.7.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.7.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.7.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.7.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.7.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.7.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.7.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.7.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.7.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.7.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.7.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.8.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.8.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.8.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.8.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.8.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.8.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.8.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.8.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.8.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.8.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.8.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.8.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.8.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.8.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.8.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.8.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.8.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.8.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.8.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.8.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.8.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.8.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.8.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.8.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.8.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.8.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.9.self_attn.k_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.9.self_attn.k_proj.bias           |        [768] |      768 |
| model.decoder.layers.9.self_attn.v_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.9.self_attn.v_proj.bias           |        [768] |      768 |
| model.decoder.layers.9.self_attn.q_proj.weight         |   [768, 768] |   589824 |
| model.decoder.layers.9.self_attn.q_proj.bias           |        [768] |      768 |
| model.decoder.layers.9.self_attn.out_proj.weight       |   [768, 768] |   589824 |
| model.decoder.layers.9.self_attn.out_proj.bias         |        [768] |      768 |
| model.decoder.layers.9.self_attn_layer_norm.weight     |        [768] |      768 |
| model.decoder.layers.9.self_attn_layer_norm.bias       |        [768] |      768 |
| model.decoder.layers.9.encoder_attn.k_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.9.encoder_attn.k_proj.bias        |        [768] |      768 |
| model.decoder.layers.9.encoder_attn.v_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.9.encoder_attn.v_proj.bias        |        [768] |      768 |
| model.decoder.layers.9.encoder_attn.q_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.9.encoder_attn.q_proj.bias        |        [768] |      768 |
| model.decoder.layers.9.encoder_attn.out_proj.weight    |   [768, 768] |   589824 |
| model.decoder.layers.9.encoder_attn.out_proj.bias      |        [768] |      768 |
| model.decoder.layers.9.encoder_attn_layer_norm.weight  |        [768] |      768 |
| model.decoder.layers.9.encoder_attn_layer_norm.bias    |        [768] |      768 |
| model.decoder.layers.9.fc1.weight                      |  [3072, 768] |  2359296 |
| model.decoder.layers.9.fc1.bias                        |       [3072] |     3072 |
| model.decoder.layers.9.fc2.weight                      |  [768, 3072] |  2359296 |
| model.decoder.layers.9.fc2.bias                        |        [768] |      768 |
| model.decoder.layers.9.final_layer_norm.weight         |        [768] |      768 |
| model.decoder.layers.9.final_layer_norm.bias           |        [768] |      768 |
| model.decoder.layers.10.self_attn.k_proj.weight        |   [768, 768] |   589824 |
| model.decoder.layers.10.self_attn.k_proj.bias          |        [768] |      768 |
| model.decoder.layers.10.self_attn.v_proj.weight        |   [768, 768] |   589824 |
| model.decoder.layers.10.self_attn.v_proj.bias          |        [768] |      768 |
| model.decoder.layers.10.self_attn.q_proj.weight        |   [768, 768] |   589824 |
| model.decoder.layers.10.self_attn.q_proj.bias          |        [768] |      768 |
| model.decoder.layers.10.self_attn.out_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.10.self_attn.out_proj.bias        |        [768] |      768 |
| model.decoder.layers.10.self_attn_layer_norm.weight    |        [768] |      768 |
| model.decoder.layers.10.self_attn_layer_norm.bias      |        [768] |      768 |
| model.decoder.layers.10.encoder_attn.k_proj.weight     |   [768, 768] |   589824 |
| model.decoder.layers.10.encoder_attn.k_proj.bias       |        [768] |      768 |
| model.decoder.layers.10.encoder_attn.v_proj.weight     |   [768, 768] |   589824 |
| model.decoder.layers.10.encoder_attn.v_proj.bias       |        [768] |      768 |
| model.decoder.layers.10.encoder_attn.q_proj.weight     |   [768, 768] |   589824 |
| model.decoder.layers.10.encoder_attn.q_proj.bias       |        [768] |      768 |
| model.decoder.layers.10.encoder_attn.out_proj.weight   |   [768, 768] |   589824 |
| model.decoder.layers.10.encoder_attn.out_proj.bias     |        [768] |      768 |
| model.decoder.layers.10.encoder_attn_layer_norm.weight |        [768] |      768 |
| model.decoder.layers.10.encoder_attn_layer_norm.bias   |        [768] |      768 |
| model.decoder.layers.10.fc1.weight                     |  [3072, 768] |  2359296 |
| model.decoder.layers.10.fc1.bias                       |       [3072] |     3072 |
| model.decoder.layers.10.fc2.weight                     |  [768, 3072] |  2359296 |
| model.decoder.layers.10.fc2.bias                       |        [768] |      768 |
| model.decoder.layers.10.final_layer_norm.weight        |        [768] |      768 |
| model.decoder.layers.10.final_layer_norm.bias          |        [768] |      768 |
| model.decoder.layers.11.self_attn.k_proj.weight        |   [768, 768] |   589824 |
| model.decoder.layers.11.self_attn.k_proj.bias          |        [768] |      768 |
| model.decoder.layers.11.self_attn.v_proj.weight        |   [768, 768] |   589824 |
| model.decoder.layers.11.self_attn.v_proj.bias          |        [768] |      768 |
| model.decoder.layers.11.self_attn.q_proj.weight        |   [768, 768] |   589824 |
| model.decoder.layers.11.self_attn.q_proj.bias          |        [768] |      768 |
| model.decoder.layers.11.self_attn.out_proj.weight      |   [768, 768] |   589824 |
| model.decoder.layers.11.self_attn.out_proj.bias        |        [768] |      768 |
| model.decoder.layers.11.self_attn_layer_norm.weight    |        [768] |      768 |
| model.decoder.layers.11.self_attn_layer_norm.bias      |        [768] |      768 |
| model.decoder.layers.11.encoder_attn.k_proj.weight     |   [768, 768] |   589824 |
| model.decoder.layers.11.encoder_attn.k_proj.bias       |        [768] |      768 |
| model.decoder.layers.11.encoder_attn.v_proj.weight     |   [768, 768] |   589824 |
| model.decoder.layers.11.encoder_attn.v_proj.bias       |        [768] |      768 |
| model.decoder.layers.11.encoder_attn.q_proj.weight     |   [768, 768] |   589824 |
| model.decoder.layers.11.encoder_attn.q_proj.bias       |        [768] |      768 |
| model.decoder.layers.11.encoder_attn.out_proj.weight   |   [768, 768] |   589824 |
| model.decoder.layers.11.encoder_attn.out_proj.bias     |        [768] |      768 |
| model.decoder.layers.11.encoder_attn_layer_norm.weight |        [768] |      768 |
| model.decoder.layers.11.encoder_attn_layer_norm.bias   |        [768] |      768 |
| model.decoder.layers.11.fc1.weight                     |  [3072, 768] |  2359296 |
| model.decoder.layers.11.fc1.bias                       |       [3072] |     3072 |
| model.decoder.layers.11.fc2.weight                     |  [768, 3072] |  2359296 |
| model.decoder.layers.11.fc2.bias                       |        [768] |      768 |
| model.decoder.layers.11.final_layer_norm.weight        |        [768] |      768 |
| model.decoder.layers.11.final_layer_norm.bias          |        [768] |      768 |
| model.decoder.layernorm_embedding.weight               |        [768] |      768 |
| model.decoder.layernorm_embedding.bias                 |        [768] |      768 |
| classification_head.dense.weight                       |   [768, 768] |   589824 |
| classification_head.dense.bias                         |        [768] |      768 |
| classification_head.out_proj.weight                    |     [2, 768] |     1536 |
| classification_head.out_proj.bias                      |          [2] |        2 |
+--------------------------------------------------------+--------------+----------+
[2024-03-30 16:00:54,595 | search.py | line 168] - INFO: Model built successfully
[2024-03-30 16:00:54,595 | search.py | line 174] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 16:00:54,595 | search.py | line 175] - INFO: Initializing the running configurations
[2024-03-30 16:00:54,601 | search.py | line 221] - INFO: Running configurations initialized successfully
[2024-03-30 16:00:54,601 | search.py | line 229] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 16:00:54,601 | search.py | line 230] - INFO: Start training
[2024-03-30 16:00:54,601 | search.py | line 234] - INFO: ***** Running training *****
[2024-03-30 16:00:54,601 | search.py | line 235] - INFO:   Num examples = 165
[2024-03-30 16:00:54,601 | search.py | line 236] - INFO:   Num Epochs = 1
[2024-03-30 16:00:54,601 | search.py | line 237] - INFO:   Instantaneous batch size per device = 16
[2024-03-30 16:00:54,601 | search.py | line 238] - INFO:   Total train batch size (w. parallel, distributed & accumulation) = 16
[2024-03-30 16:00:54,601 | search.py | line 239] - INFO:   Gradient Accumulation steps = 1
[2024-03-30 16:00:54,601 | search.py | line 240] - INFO:   Total optimization steps = 11
[2024-03-30 16:00:56,798 | search.py | line 328] - INFO:  
[2024-03-30 16:00:56,798 | search.py | line 329] - INFO: ***** Running evaluation *****
[2024-03-30 16:00:56,798 | search.py | line 330] - INFO:   Num queries = 516
[2024-03-30 16:00:56,798 | search.py | line 331] - INFO:   Num codes = 404
[2024-03-30 16:00:56,798 | search.py | line 332] - INFO:   Batch size = 32
[2024-03-30 16:00:58,701 | search.py | line 343] - INFO: {'valid_mrr': 0.0001293536401605883, 'valid_num_queries': 516, 'valid_num_codes': 404}
[2024-03-30 16:00:58,702 | search.py | line 349] - INFO: Training finished
[2024-03-30 16:00:58,703 | search.py | line 354] - INFO: ----------------------------------------------------------------------------------------------------
[2024-03-30 16:00:58,703 | search.py | line 355] - INFO: Start testing
[2024-03-30 16:00:58,708 | search.py | line 368] - INFO: ***** Running prediction *****
[2024-03-30 16:00:58,708 | search.py | line 369] - INFO:   Num queries = 110
[2024-03-30 16:00:58,708 | search.py | line 370] - INFO:   Num codes = 404
[2024-03-30 16:00:58,708 | search.py | line 371] - INFO:   Batch size = 32
[2024-03-30 16:01:00,116 | search.py | line 381] - INFO: {'test_mrr': 6.83526999316473e-05, 'test_num_queries': 110, 'test_num_codes': 404}
[2024-03-30 16:01:00,116 | search.py | line 382] - INFO: Testing finished

```