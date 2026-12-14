# HistoFold

**Author and maintainer:** Pranav Chowdary Nagothu

Healthcare machine-learning research code for breast histopathology classification using BreakHis images. The decision has two steps: benign versus malignant, followed by one of four malignant subtypes: ductal, lobular, mucinous or papillary.

## Included source

- `magset/`: feature extraction, classifiers, training/evaluation methods and research utilities.
- `tests/`: source-level and model/protocol checks.
- `app/api/breakhis_api/`: local inference API, image validation, bundle loading and explanation code.
- `app/api/tests/`: API unit and integration test code.
- `app/web/`: research interface source and package configuration.

This is a curated source release. Private operational instructions, cluster paths, internal run records, generated evidence files, screenshots, binary reports, raw data and model weights are not included. Some historical research utilities and tests expect separately supplied assets or evidence. Their presence does not imply that all historical experiments can be replayed from this source alone.

## Model and evaluation

The recorded frozen UNI2-h Lang-exact experiment achieved 70.83% five-category accuracy, compared with 56.51% for a rebuilt ResNet-50 + XGBoost baseline. Results average ten patient-ID-grouped evaluation splits with matched preprocessing. These are development results on previously used data, not an independent clinical evaluation. The current app model is a UNI2-h + CONCH bundle; its deployment fit is separate from the quoted UNI2-h benchmark.

## Local setup

Use Python 3.11. Install research requirements with `python -m pip install -r requirements.txt`. The neural methods additionally require compatible PyTorch, torchvision and encoder dependencies. The inference API has separate pinned requirements in `app/api/requirements.txt`.

Run the lightweight protocol checks from the repository root:

```sh
python -m unittest discover -s tests -p test_protocol.py -v
```

For the API, install its requirements into a virtual environment and supply licensed encoder weights and compatible model bundles through the documented configuration variables in `app/api/breakhis_api/config.py`. Start from the repository root:

```sh
python -m uvicorn breakhis_api.main:build_default_app --factory --app-dir app/api --host 127.0.0.1 --port 8000 --workers 1
```

For the interface, install dependencies from `app/web` with `pnpm install` and start `pnpm dev`. Full inference and integration tests require separately supplied licensed weights and model bundles; raw data and those assets must not be committed.

## Research use

The API returns gate/subtype predictions, confidence, timing and optional explanation maps. Heatmaps indicate model sensitivity and are not validated tumor-localization labels. This software is for research, not clinical diagnosis.
