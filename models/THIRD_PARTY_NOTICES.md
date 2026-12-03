# Third-party model notices

The on-device model files in this directory are derived from the following works.

| File | Source | License |
|---|---|---|
| `embed.tflite` | MobileNetV3-Large ImageNet weights, [torchvision](https://github.com/pytorch/vision) | BSD-3-Clause |
| `nima_tech.tflite`, `nima_aes.tflite` | [NIMA](https://github.com/idealo/image-quality-assessment) (idealo), LiteRT build by [litert-community](https://huggingface.co/litert-community/NIMA-LiteRT) | Apache-2.0 |
| `clip_vision.tflite`, `clip_labels.bin`, `clip_text.tflite`, `clip_vocab.txt` | [Chinese-CLIP](https://github.com/OFA-Sys/Chinese-CLIP) ViT-B/16 (OFA-Sys) | MIT |

The files were converted to LiteRT format and quantized; no further training was applied.
