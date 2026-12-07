# Kokoro voice model, "clear" version (for the Cuimora app)

`model.onnx` (split into `model.onnx.001` and `.002` because GitHub limits files to 100 MB;
the app joins them while downloading).

- Source: Kokoro-82M v1.0 (hexgrad), converted to ONNX by the sherpa-onnx authors
  (huggingface.co/csukuangfj/kokoro-multi-lang-v1_0, `model.onnx`). Licence: Apache-2.0 (see LICENSE).
- Change made for Cuimora: weights quantized to 8 bits with ONNX Runtime's `quantize_dynamic`,
  except the sound-producing part (`/decoder/generator`), which is kept at full precision.
  This removes most of the hiss of the fully 8-bit version.
- SHA-256 of the joined file: 2b0e8d97e9e48f48419570af748194f7d4a1f6711938862f8466ea755efa2095 (189,626,685 bytes)
