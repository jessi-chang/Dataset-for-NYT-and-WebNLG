# Dataset and Preprocessing README

This document describes the dataset structure, dataset versions, preprocessing logic, and usage of `process4detailed.py` in this project. The project is modified to support the EnInfo-Mulscal FCNN modules.

## 1. Dataset Directory Structure

The dataset files are stored under the `data/` directory:

```text
└── data/
    ├── NYT/
    │   ├── train_triples.json
    │   ├── val_triples.json
    │   ├── test_triples.json
    │   └── rel2id.json
    ├── NYT-star/
    │   ├── train_triples.json
    │   ├── val_triples.json
    │   ├── test_triples.json
    │   └── rel2id.json
    ├── WebNLG/
    │   ├── train_triples.json
    │   ├── val_triples.json
    │   ├── test_triples.json
    │   └── rel2id.json
    ├── WebNLG-star/
    │   ├── train_triples.json
    │   ├── val_triples.json
    │   ├── test_triples.json
    │   └── rel2id.json
    └── process4detailed.py
```

The code chooses a dataset according to the `--corpus_type` argument:

| Command argument | Loaded directory |
|---|---|
| `--corpus_type=NYT` | `data/NYT/` |
| `--corpus_type=NYT-star` | `data/NYT-star/` |
| `--corpus_type=WebNLG` | `data/WebNLG/` |
| `--corpus_type=WebNLG-star` | `data/WebNLG-star/` |

If `--corpus_type` is not specified, the default dataset is `NYT`.

## 2. Dataset Versions

This project contains both standard and star versions of NYT and WebNLG.

| Dataset | Meaning |
|---|---|
| `NYT` | Standard NYT dataset used in relational triple extraction. |
| `NYT-star` | Star version of NYT. It has a slightly different triple distribution from standard NYT. |
| `WebNLG` | Standard WebNLG dataset used in relational triple extraction. |
| `WebNLG-star` | Star version of WebNLG. It has fewer relation types than standard WebNLG in this code package. |

For the paper setting where NYT uses the star version and WebNLG uses the standard version, use:

```bash
python train.py --corpus_type=NYT-star ...
python train.py --corpus_type=WebNLG ...
```

## 3. Raw Sample Format

Each `*_triples.json` file contains a list of samples. Each sample usually contains:

```json
{
  "text": "...",
  "triple_list": [
    ["subject entity", "relation", "object entity"]
  ]
}
```

The field `triple_list` is the main supervision source. During training, each triple is converted into relation labels, subject/object BIO tags, and a subject-object correspondence matrix.

## 4. Relation Mapping File

Each dataset directory contains `rel2id.json`. The code loads relation mappings from this file in `utils.py`:

```python
self.rel2idx = json.load(open(self.data_dir / 'rel2id.json', 'r', encoding='utf-8'))[-1]
self.rel_num = len(self.rel2idx)
```

Therefore, the number of relation types is determined by the selected dataset directory.

| Dataset | Number of relations |
|---|---:|
| `NYT` | 24 |
| `NYT-star` | 24 |
| `WebNLG` | 216 |
| `WebNLG-star` | 171 |

## 5. Dataset Statistics in This Code Package

### 5.1 Standard Versions

| Dataset | Split | Normal | SEO | EPO | SOO | ALL | Triples | Relations |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| NYT | train | 35005 | 14374 | 11991 | 1230 | 56196 | 94222 | 24 |
| NYT | val | 3143 | 1320 | 1030 | 120 | 5000 | 8489 | 24 |
| NYT | test | 3071 | 1273 | 1168 | 117 | 5000 | 8616 | 24 |
| WebNLG | train | 1774 | 3154 | 40 | 604 | 5019 | 11313 | 216 |
| WebNLG | val | 148 | 343 | 5 | 60 | 500 | 1224 | 216 |
| WebNLG | test | 239 | 448 | 6 | 85 | 703 | 1607 | 216 |

### 5.2 Star Versions

| Dataset | Split | Normal | SEO | EPO | SOO | ALL | Triples | Relations |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| NYT-star | train | 36971 | 14735 | 9782 | 0 | 56195 | 88253 | 24 |
| NYT-star | val | 3303 | 1350 | 849 | 0 | 4999 | 7976 | 24 |
| NYT-star | test | 3266 | 1297 | 978 | 0 | 5000 | 8110 | 24 |
| WebNLG-star | train | 1595 | 3402 | 227 | 0 | 5019 | 11776 | 171 |
| WebNLG-star | val | 182 | 318 | 16 | 0 | 500 | 1118 | 171 |
| WebNLG-star | test | 245 | 457 | 26 | 0 | 703 | 1591 | 171 |

> Note: Normal, SEO, EPO, and SOO are dataset pattern categories used to describe relational overlap patterns. They are not mutually exclusive. Therefore, their counts may not sum to `ALL`.

## 6. Meaning of Overlap Patterns

The script `process4detailed.py` classifies each sample according to the triples in `triple_list`.

### 6.1 Normal

A sample is classified as `Normal` when it does not contain the overlap patterns defined below.

### 6.2 EPO: Entity Pair Overlap

A sample is classified as `EPO` when the same subject-object entity pair appears in more than one triple.

In `process4detailed.py`, this is detected by comparing the number of entity pairs with the number of triples:

```python
entity_pair = [(tri[0], tri[-1]) for tri in triples]
if len(set(entity_pair)) != len(triples):
    pattern.add('EPO')
```

### 6.3 SEO: Single Entity Overlap

A sample is classified as `SEO` when an entity is shared by different entity pairs.

In `process4detailed.py`, this is detected by comparing the number of unique entities with twice the number of unique entity pairs:

```python
entities.add(triple[0])
entities.add(triple[-1])
if len(entities) != len(set(entity_pair)) * 2:
    pattern.add('SEO')
```

### 6.4 SOO: Subject-Object Overlap

A sample is classified as `SOO` when the subject string contains the object string or the object string contains the subject string.

In `process4detailed.py`, this is implemented as:

```python
def is_soo(triple):
    if (triple[0] in triple[-1]) or (triple[-1] in triple[0]):
        return True
    else:
        return False
```

## 7. What `process4detailed.py` Does

The script `data/process4detailed.py` is used for dataset analysis and subset generation. It does not create the main training labels used by `train.py`. Instead, it generates additional files for detailed evaluation or analysis.

The script processes the following four datasets:

```python
corpus_type = ['NYT-star', 'WebNLG-star', 'NYT', 'WebNLG']
```

For each dataset, it reads:

```text
./<dataset>/test_triples.json
```

Then it performs two kinds of processing.

### 7.1 Generate Pattern-based Test Subsets

For each test sample, the script identifies its overlap pattern using `overlapping_search()` and saves separate JSON files:

```text
Normal_triples.json
SEO_triples.json
EPO_triples.json
SOO_triples.json
```

Only detected pattern files are generated. If a dataset has no SOO samples, `SOO_triples.json` may not be generated.

### 7.2 Generate Triple-number-based Test Subsets

The script also groups test samples by the number of triples in each sentence:

```python
if len(d['triple_list']) >= 5:
    num_dict[5].append(d)
else:
    num_dict[len(d['triple_list'])].append(d)
```

It saves files such as:

```text
1_triples.json
2_triples.json
3_triples.json
4_triples.json
5_triples.json
```

Here `5_triples.json` means samples with five or more triples.

## 8. How to Run `process4detailed.py`

Run the script from the `data/` directory:

```bash
cd data
python process4detailed.py
```

Do not run it from the project root unless you modify the file paths, because the script uses relative paths such as:

```python
./NYT-star/test_triples.json
```

After running, each dataset directory will contain additional analysis files, for example:

```text
data/WebNLG/
├── Normal_triples.json
├── SEO_triples.json
├── EPO_triples.json
├── SOO_triples.json
├── 1_triples.json
├── 2_triples.json
├── 3_triples.json
├── 4_triples.json
└── 5_triples.json
```

## 9. Training Data Preprocessing in the Model

The actual training preprocessing is mainly implemented in `dataloader.py` and `dataloader_utils.py`, not in `process4detailed.py`.

During training, the model converts each sample into:

| Processed field | Meaning |
|---|---|
| `input_ids` | Token IDs produced by the BERT tokenizer. |
| `attention_mask` | Mask indicating valid tokens and padded positions. |
| `rel_tags` | Multi-hot relation labels for sentence-level relation prediction. |
| `potential_rels` | Candidate relation IDs used for relation-conditioned decoding. |
| `seq_tags` | Subject/object BIO tags under a candidate relation. |
| `corres_tags` | Subject-object correspondence matrix. |

The model jointly optimizes:

```text
relation prediction loss + entity recognition loss + correspondence matrix loss
```

## 10. Common Training Commands

### 10.1 Train on NYT-star

```bash
python train.py \
  --ex_index=1 \
  --epoch_num=50 \
  --corpus_type=NYT-star \
  --ensure_corres \
  --ensure_rel \
  --use_multiscale_cnn \
  --dcnn_num_blocks=4 \
  --use_corres_attention \
  --enhance_sub \
  --enhance_corres
```

### 10.2 Train on Standard WebNLG

```bash
python train.py \
  --ex_index=2 \
  --epoch_num=50 \
  --corpus_type=WebNLG \
  --ensure_corres \
  --ensure_rel \
  --use_multiscale_cnn \
  --dcnn_num_blocks=1 \
  --use_corres_attention \
  --enhance_sub
```

### 10.3 Train Without Multi-scale CNN

```bash
python train.py \
  --epoch_num=50 \
  --corpus_type=WebNLG \
  --ensure_corres \
  --ensure_rel \
  --no_multiscale_cnn
```

## 11. Evaluation Commands

### 11.1 Evaluate on Test Set

```bash
python evaluate.py \
  --ex_index=1 \
  --mode=test \
  --corpus_type=NYT-star \
  --ensure_corres \
  --ensure_rel \
  --restore_file=best \
  --corres_threshold=0.5 \
  --rel_threshold=0.5
```

### 11.2 Evaluate on Validation Set

```bash
python evaluate.py \
  --ex_index=1 \
  --mode=val \
  --corpus_type=NYT-star \
  --ensure_corres \
  --ensure_rel \
  --restore_file=best
```

## 12. Important Notes

1. `process4detailed.py` is for dataset analysis and test subset generation. It is not the main training-label generator.
2. The training pipeline reads `train_triples.json`, `val_triples.json`, `test_triples.json`, and `rel2id.json` directly.
3. The selected dataset is controlled by `--corpus_type`.
4. For the paper setting, NYT should be specified as `NYT-star`, while WebNLG should be specified as `WebNLG`.
5. Star and standard datasets should not be mixed in the same comparison unless explicitly stated in the paper.
6. The overlap categories are used for dataset characterization and detailed analysis, not as extra class labels during training.
7. If the BERT model is stored locally, make sure `pytorch_model.bin`, `config.json`, and `vocab.txt` are complete files rather than Git LFS pointer files.

## 13. Suggested Dataset Description for the Paper

For the current experimental setting, the dataset description can be written as:

```text
We evaluate the proposed model on NYT-star and the standard WebNLG dataset. The NYT-star dataset almost follows the relationship triple extraction setting of the CasRel/PRGC model, while WebNLG is used in its standard relational triple extraction version. Before training, each sentence is tokenized using the BERT tokenizer and converted into relation multi-label targets, relation-conditioned subject/object BIO tags, and subject-object correspondence matrices. The Normal, SEO, EPO, and SOO statistics are used only to characterize the complexity of the datasets and are not used as independent training labels.
```
