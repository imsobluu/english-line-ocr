# English Line OCR

PP-OCRv5 recognizer adapted for English text lines. Input is a single cropped line. Greedy CTC decoding returns text.

## Model details

- **Status** Experimental candidate for offline evaluation.
- **Runtime** ONNX Runtime CPU with one intra-op and one inter-op thread.
- **Input** Float32 NCHW, ['dynamic', 3, 48, 'dynamic']. Supply upright pixels. EXIF rotation is left to the caller.
- **Default export** `qat`. Use `--variant` to select an export.
- **Scope** Independent production accuracy and end-to-end latency remain unverified.

| Variant | Artifact | Bytes |
| --- | --- | ---: |
| qat | models/english-line-ocr-qat.onnx | 2,198,929 |

## Inference

Run from a complete repository checkout with Python 3.12.

```sh
python -m pip install -r requirements.txt
shasum -a 256 -c SHA256SUMS
python infer.py input.jpg
```

## Training and evaluation

Quantization-aware fine-tuning used CTC loss and FP32 distillation on 1009 lines from synthetic strings and template labels.

233/259 exact matches on template labels. Development groups were reused. General transcription error remains unmeasured.

The repository contains a training summary and inference artifacts. Training data and optimizer state remain outside the repository. Use independent labels before making automated decisions.

[Architecture](ARCHITECTURE.md) · [Agent guide](AGENTS.md) · [Contributing](CONTRIBUTING.md) · [Model card](docs/MODEL_CARD.md) · [Results](benchmarks/results.json)

## Provenance

The weights and character vocabulary derive from [PaddlePaddle en PP-OCRv5 mobile recognition](https://huggingface.co/PaddlePaddle/en_PP-OCRv5_mobile_rec), Apache License 2.0. The exported model incorporates task-specific fine-tuning and quantization.

[Hugging Face model](https://huggingface.co/imsobluu/english-line-ocr)

## License

The code and model weights are licensed under the [Apache License 2.0](LICENSE). Third-party materials retain their respective licenses.
