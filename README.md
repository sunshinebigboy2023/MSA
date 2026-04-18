# MSA

MSA is a local multimodal sentiment analysis project. It wraps the DT-MSA / MoMKE inference pipeline as a reusable Python service and supports text, audio, video, or precomputed feature inputs.

The service can extract missing features, route Chinese inputs to SIMS checkpoints and English inputs to CMUMOSI checkpoints, then return a structured sentiment / emotion result through either a CLI or a lightweight HTTP API.

## Features

- Text, audio, video, and precomputed feature input scenarios.
- Whisper-based transcription for audio and video speech.
- DeBERTa text features, wav2vec audio features, and OpenFace + MANet visual features.
- Automatic checkpoint discovery under `models/` by condition filename, such as `test-condition-t.pth` or `test-condition-atv.pth`.
- Language-aware routing: Chinese text uses SIMS, while English or non-Chinese text uses CMUMOSI.
- Task status and result endpoints for local service integration.

## Project Structure

```text
MSA/
├── DT-MSA/                 # DT-MSA / MoMKE model code
├── GCNet/                  # Feature extraction utilities
├── msa_service/            # Standalone service, CLI, HTTP controller, domain models
├── docs/                   # API and scenario documentation
├── tests/                  # Pytest coverage for service behavior
├── config.py               # Local path configuration
├── requirements-standalone.txt
├── dataset/                # Local datasets, if prepared
├── models/                 # Local checkpoints, if prepared
├── tools/                  # Local external tools and pretrained assets
└── outputs/                # Local inference outputs
```

Large datasets, checkpoints, and external tool binaries are expected to be prepared locally and may not be included in the repository.

## Installation

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements-standalone.txt
```

Runtime feature extraction may also require local assets under `tools/`, for example Whisper, wav2vec, OpenFace, MANET, and FFmpeg resources. See `docs/service-scenarios.md` for the expected local dependency layout.

## Prepare Models

Place condition-specific checkpoints under `models/`. The service discovers checkpoint files recursively by names like:

```text
models/**/test-condition-t.pth
models/**/test-condition-at.pth
models/**/test-condition-atv.pth
```

Common condition keys:

- `t`: text only.
- `a`: audio only.
- `v`: video only.
- `at`: audio + text.
- `av`: audio + video.
- `tv`: text + video.
- `atv`: audio + text + video.

A request must resolve to a feature combination with a matching checkpoint.

## CLI Usage

Text input:

```powershell
python -m msa_service.cli --checkpoint models --text "我很高兴"
```

Audio input:

```powershell
python -m msa_service.cli --checkpoint models --audio-file temp/sims_smoke/audio.wav --output outputs/result.json
```

Precomputed features:

```powershell
python -m msa_service.cli `
  --checkpoint models `
  --audio-feature-path dataset/CMUMOSI/features/wav2vec-large-c-UTT/03bSnISJMiM_1.npy `
  --text-feature-path dataset/CMUMOSI/features/deberta-large-4-UTT/03bSnISJMiM_1.npy
```

## HTTP API

Start the local service:

```powershell
python -m msa_service.controller.http_server --host 127.0.0.1 --port 8000
```

Submit a text analysis task:

```powershell
curl -X POST http://127.0.0.1:8000/analyze `
  -H "Content-Type: application/json" `
  -d "{\"text\":\"我很高兴\"}"
```

Query task status:

```powershell
curl http://127.0.0.1:8000/task/<taskId>
```

Query final result:

```powershell
curl http://127.0.0.1:8000/result/<taskId>
```

More examples are available in [`docs/http-api.md`](docs/http-api.md).

## Result Metadata

Successful responses include fields such as:

- `usedModalities`
- `missingModalities`
- `emotionLabel`
- `sentimentPolarity`
- `score`
- `confidence`
- `transcript`
- `featureStatus`
- `language`
- `modelDataset`
- `modelCondition`
- `processingTimeMs`

## Tests

Run the service test suite with:

```powershell
pytest tests
```

## Documentation

- [`docs/http-api.md`](docs/http-api.md): local HTTP API examples.
- [`docs/service-scenarios.md`](docs/service-scenarios.md): supported input scenarios and local dependency notes.
