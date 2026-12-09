# Thành phần bên thứ ba

EULA của ứng dụng không hạn chế các quyền theo giấy phép riêng của từng
thành phần. Xem `THIRD_PARTY_SOURCES.md` và `licenses/sources/` trong bộ cài
để nhận nguồn Eigen tương ứng theo MPL-2.0. Danh sách dưới đây bao gồm cả
backend/model tùy chọn; xem `offline-meeting-package.json` và
`package-manifest.json` để biết nội dung thực tế của bộ cài.

Đây là danh sách nguồn và nghĩa vụ cần giữ khi đóng gói. Bộ cài Windows
phát hành không chứa FFmpeg CLI, libmpv hay thư viện GPL/AGPL; ghi âm và phát
lại Opus dùng libopus/libogg/SpeexDSP BSD-3-Clause được biên dịch trực tiếp
trong plugin `meeting_audio_codec`.

Đợt nâng cấp multi-ASR thêm Moonshine Voice 0.1.6 và hai bộ weights English
streaming tùy chọn. Zipformer và QuickMT giữ nguyên.

| Thành phần | Giấy phép / nguồn |
|---|---|
| Flutter | BSD-3-Clause — https://github.com/flutter/flutter/blob/master/LICENSE |
| Whisper Base / Small INT8 | MIT — https://github.com/openai/whisper ; model tải riêng qua catalog |
| Viet-ASR | Apache-2.0 — https://huggingface.co/dangvansam/viet-asr ; model tải riêng |
| Silero VAD | MIT — https://github.com/snakers4/silero-vad ; đi kèm gói Viet-ASR tải riêng |
| Supertonic 3 INT8 | OpenRAIL-M — https://huggingface.co/Supertone/supertonic-3 ; giọng đọc tùy chọn, tải riêng, cần giữ các điều kiện sử dụng của model |
| unorm_dart | MIT — https://pub.dev/packages/unorm_dart ; toàn văn trong assets/licenses/unorm-dart.txt |
| sherpa-onnx và checkpoint Zipformer đã chọn | Apache-2.0 — https://github.com/k2-fsa/sherpa-onnx và model card trong models/asr |
| Moonshine Voice 0.1.6, Windows x64 C ABI 30000 | MIT; wheel và DLL được ghim SHA-256 trong `app/windows/runtime/moonshine-runtime.json`. https://github.com/moonshine-ai/moonshine ; `licenses/moonshine/MOONSHINE-RUNTIME-MIT.txt` |
| Moonshine Small Streaming English 123M / Medium Streaming English 245M | MIT cho đúng English streaming weights theo https://github.com/moonshine-ai/moonshine/blob/d8d8fa29d05ca67441a7719e70099f9f48917a93/docs/license.md ; native catalog `quantized_26_11_02`, kèm tokenizer.bin; giữ `licenses/moonshine/MOONSHINE-ENGLISH-WEIGHTS-MIT.txt` và `WEIGHTS-SCOPE.md`. Không suy rộng sang các model non-English legacy |
| ONNX Runtime CPU 1.28 (dùng chung bởi Zipformer/Moonshine) | MIT — https://github.com/microsoft/onnxruntime ; `licenses/moonshine/ONNXRUNTIME-MIT.txt` |
| Moonshine native dependencies | Eigen: MPL-2.0 subset, utf8proc: MIT, utf-8: Boost-1.0, kissfft: BSD-3-Clause, nlohmann/json: MIT, kaldi-native-fbank: Apache-2.0. Toàn văn ở `licenses/moonshine/`. Mã nguồn tương ứng để kiểm tra/nhận phần MPL: https://github.com/moonshine-ai/moonshine/tree/d8d8fa29d05ca67441a7719e70099f9f48917a93/core/third-party ; upstream build excludes Eigen non-MPL files |
| SMaLL-100 ONNX | MIT — https://huggingface.co/casawolice/small100-onnx |
| Bergamot Translator v0.4.5 | MPL-2.0 — https://github.com/browsermt/bergamot-translator |
| Mozilla EN→VI model | Chưa xác minh được license riêng của đúng weights Remote Settings; metadata đã tải không có trường license. License repo mã nguồn là MPL-2.0, không tự suy thành license weights. Cần xác nhận với Mozilla trước khi phân phối; records/hash ở models/mt_bergamot |
| CTranslate2 | MIT — https://github.com/OpenNMT/CTranslate2 |
| OPUS-MT EN→VI | Apache-2.0 theo model card — https://huggingface.co/Helsinki-NLP/opus-mt-en-vi. Gói INT8 tải trong ứng dụng dùng bản chuyển đổi CTranslate2 https://huggingface.co/manancode/opus-mt-en-vi-ctranslate2-android/tree/ad8a7a1542edbe1fc976f71ee85a96a1f2228fb9 |
| QuickMT EN→VI | CC-BY-4.0 — https://huggingface.co/quickmt/quickmt-en-vi ; giữ attribution QuickMT |
| VinAI Translate v2 | AGPL-3.0 — https://huggingface.co/vinai/vinai-translate-en2vi-v2 ; attribution/citation theo https://github.com/VinAIResearch/VinAI_Translate |
| Qwen3-0.6B / bản quantized đang dùng | Apache-2.0 — https://huggingface.co/Qwen/Qwen3-0.6B và https://huggingface.co/unsloth/Qwen3-0.6B-GGUF |
| Qwen3.5-0.8B / 2B | Apache-2.0; official checkpoints: https://huggingface.co/Qwen/Qwen3.5-0.8B , https://huggingface.co/Qwen/Qwen3.5-2B ; text-only Q4_K_M conversions: https://huggingface.co/unsloth/Qwen3.5-0.8B-GGUF , https://huggingface.co/unsloth/Qwen3.5-2B-GGUF |
| LFM3-1.7B QAD-Q4_0 | LFM Open License v1.0 (lfm1.0), NOT Apache-2.0. Retain license and review commercial/distribution conditions: https://huggingface.co/LiquidAI/LFM3-1.7B-GGUF/blob/main/LICENSE . Pinned source and hashes in models/llm/lfm3_17b.manifest.json |
| Gemma 4 E2B IT QAT Q4_0 | Apache-2.0. Google DeepMind checkpoint and GGUF: https://huggingface.co/google/gemma-4-E2B-it-qat-q4_0-gguf |
| llama.cpp | MIT — https://github.com/ggml-org/llama.cpp |
| scrollable_positioned_list 0.3.8 | BSD-3-Clause, Copyright 2018 the Dart project authors; https://github.com/google/flutter.widgets/tree/master/packages/scrollable_positioned_list ; retain package LICENSE |
| SQLite | Public domain — https://www.sqlite.org/copyright.html |
| libopus 1.5.2 | BSD-3-Clause — https://opus-codec.org/ ; source vendored at `app/packages/meeting_audio_codec/third_party/opus`; giữ nguyên `licenses/OPUS-LICENSE.txt` (tệp COPYING của bản 1.5.2, gồm copyright Xiph.Org, Skype Limited, Octasic, Jean-Marc Valin, CSIRO, Mozilla, Amazon và các tác giả khác) |
| libogg 1.3.5 | BSD-3-Clause — https://www.xiph.org/ogg/ ; source vendored at `app/packages/meeting_audio_codec/third_party/libogg`; giữ nguyên `licenses/LIBOGG-LICENSE.txt` (tệp COPYING của bản 1.3.5, copyright Xiph.org Foundation) |
| SpeexDSP 1.2.1 (chỉ bộ lấy mẫu lại) | BSD-3-Clause — https://www.speex.org/ ; source vendored at `app/packages/meeting_audio_codec/third_party/speexdsp`; giữ nguyên `licenses/SPEEXDSP-LICENSE.txt` (tệp COPYING của bản 1.2.1, copyright Jean-Marc Valin, Thorvald Natvig và Xiph.Org Foundation) |
| meeting_audio_codec (mã dự án) | MIT — `app/packages/meeting_audio_codec/LICENSE`; phần mã này chỉ điều phối libopus/libogg/SpeexDSP và WASAPI, không thay đổi license của các thư viện đã vendor |
| Python 3.13 embeddable | Python Software Foundation License 2.0 — https://docs.python.org/3/license.html ; giữ `engine/python/LICENSE.txt` |
| CTranslate2 4.9.0 | MIT — https://github.com/OpenNMT/CTranslate2 |
| SentencePiece 0.2.3 | Apache-2.0 — https://github.com/google/sentencepiece |
| NumPy 2.5.5 | BSD-3-Clause — https://numpy.org/doc/stable/license.html |
| PyYAML 6.0.3 | MIT — https://github.com/yaml/pyyaml |
| setuptools 80.9.0 | MIT — https://github.com/pypa/setuptools |
| OpenSSL (trong Python embeddable) | Apache-2.0 — https://www.openssl.org/source/license.html |
| Node.js (chỉ khi đóng gói Bergamot) | MIT — https://github.com/nodejs/node/blob/main/LICENSE |
| Google ML Kit | Điều khoản SDK Google, không phải model nguồn mở — https://developers.google.com/ml-kit/terms |

ML Kit chỉ nằm trong flavor Android `mlkit`. Nội dung và kết quả dịch được xử
lý trên thiết bị; Google mô tả việc SDK có thể gửi metrics sử dụng/hiệu năng và
liên lạc máy chủ khi có mạng. Flavor `strictOffline` không liên kết SDK ML Kit.
Không mô tả flavor ML Kit là “không analytics”.

VinAI (AGPL-3.0) và Bergamot (MPL-2.0) chỉ là backend/model tùy chọn cho bản
phát triển; gói Windows mặc định chứa ASR Zipformer, QuickMT và các runtime
đã liệt kê ở trên. Cờ `-IncludeMoonshineModels` thêm hai bộ weights MIT;
không chứa checkpoint FP32 nghiên cứu, audio benchmark hay model AGPL/GPL.

Kết quả benchmark không chuyển giao quyền phân phối model. Manifest của từng
model ghi checkpoint/revision, nguồn, kích thước và SHA-256; lưu cùng bản build
để tái lập và kiểm tra nguồn gốc.
