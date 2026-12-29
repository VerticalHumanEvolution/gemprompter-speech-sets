# gemprompter-speech-sets

Speech recognition sets for the GemPrompter teleprompter (Android and iPhone). Every set is a separate release; the release tag is the set name.

Some files were changed by us to run on a phone. The authors of the original models do not endorse GemPrompter.

| Sets | Author and original | Licence | Changes |
|---|---|---|---|
| `nvidia-ar-1`, `nvidia-be-1`, `nvidia-de-1`, `nvidia-hy-1`, `nvidia-kk-1` | NVIDIA, [NeMo FastConformer Hybrid Large](https://huggingface.co/nvidia); ONNX export by [OpenVoiceOS](https://huggingface.co/OpenVoiceOS-Model-Exports) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | sherpa-onnx metadata added |
| `nvidia-fil-1` | NCSpeech, [stt_tl_fastconformer_hybrid_large](https://huggingface.co/NCSpeech/stt_tl_fastconformer_hybrid_large), based on NVIDIA NeMo; ONNX export by OpenVoiceOS | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | quantized to int8, sherpa-onnx metadata added |
| `ai4bharat-*-1` | AI4Bharat, [IndicConformer](https://huggingface.co/ai4bharat); ONNX export by OpenVoiceOS | [MIT](https://opensource.org/license/mit) | sherpa-onnx metadata added |
| `meta-omni-300m-v2-1` | Meta, [Omnilingual ASR](https://github.com/facebookresearch/omnilingual-asr), CTC 300M v2; ONNX export by [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | none |
| `vosk-small-*-ios-1` | Alpha Cephei, [Vosk models](https://alphacephei.com/vosk/models) | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | acoustic model converted to ONNX int8 with sherpa-onnx scripts, files compressed with xz |
| `zipformer-zh-1` | X-ASR; ONNX export by sherpa-onnx | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | files renamed |
| `zipformer-th-1` | yfyeung, [icefall-asr-gigaspeech2-th-zipformer-2024-06-20](https://huggingface.co/yfyeung/icefall-asr-gigaspeech2-th-zipformer-2024-06-20); ONNX export by sherpa-onnx | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | files renamed |

The files are provided as is, without warranty. Released files are never replaced: a changed set gets a new name.
