# ব্যবহৃত জিনিস ও লাইসেন্স

২৯ ডিসেম্বর ২০২৬-এ দেখা। লাইসেন্সের পুরো লেখা [licenses](licenses) ফোল্ডারে।

| জিনিস | কাজ | লাইসেন্স |
|---|---|---|
| [sherpa-onnx 2.0.4](https://github.com/k2-fsa/sherpa-onnx) | ভয়েস মডেল চালানো | [Apache-2.0](licenses/Apache-2.0.txt) |
| [ONNX Runtime](https://github.com/microsoft/onnxruntime), sherpa-onnx-এর ভেতরে | একই | [MIT](licenses/ONNX-Runtime-MIT.txt), [ভেতরের অন্য জিনিস](licenses/ONNX-Runtime-ThirdPartyNotices.txt) |
| sherpa-onnx KWS zipformer gigaspeech 3.3M | ডাক শোনা | [Apache-2.0](licenses/Apache-2.0.txt) |
| NVIDIA NeMo Parakeet TDT-CTC 110M, sherpa-onnx-এর জন্য বদলানো আর ছোট করা (int8) | ইংরেজি শোনা | [CC BY 4.0](licenses/CC-BY-4.0.txt), মূল মডেল NVIDIA-র |
| Vosk Bengali streaming zipformer, ছোট করা (int8) | বাংলা নির্দেশ শোনা | [Apache-2.0](licenses/Apache-2.0.txt) |
| [Silero VAD](https://github.com/snakers4/silero-vad) | কথা কখন শেষ হলো ধরা | [MIT](licenses/Silero-VAD-MIT.txt) |
| [বাংলা](https://bn.wiktionary.org) ও [ইংরেজি](https://en.wiktionary.org) Wiktionary, লেখক সেখানকার অবদানকারীরা | শব্দের মানে | [CC BY-SA 4.0](licenses/CC-BY-SA-4.0.txt) |
| [FrequencyWords](https://github.com/hermitdave/FrequencyWords) | কোন শব্দ কত প্রচলিত | [CC BY-SA 4.0](licenses/CC-BY-SA-4.0.txt) |
| [SCOWL](http://wordlist.aspell.net) | ইংরেজি শব্দের তালিকা | [নিজস্ব, বাধাহীন](licenses/SCOWL-Copyright.txt) |
| [ML Kit Translate](https://developers.google.com/ml-kit/language/translation/translation-terms) | বাক্যের অফলাইন অনুবাদ | Google-এর শর্ত |
| [anthropic-java 3.27.0](https://github.com/anthropics/anthropic-sdk-java) | Claude | লাইসেন্সের কপি অ্যাপ ফাইলের `META-INF/licenses`-এ |
| OkHttp, Kotlin, Jetpack Compose, AndroidX | অ্যাপের কাঠামো | [Apache-2.0](licenses/Apache-2.0.txt) |

**অভিধানের ফাইল** Wiktionary, FrequencyWords আর SCOWL মিলিয়ে বানানো ও বদলানো। সেটা [CC BY-SA 4.0](licenses/CC-BY-SA-4.0.txt) শর্তে যে কেউ ব্যবহার করতে পারেন। APK ফাইলটা zip হিসেবে খুললে `assets/dictionary.tsv` নামে পাবেন।

## অনলাইন AI

ব্যবহারকারী নিজের key বসান, তাই প্রতিটার নিজের শর্ত খাটে: [Gemini](https://ai.google.dev/gemini-api/terms), [Claude](https://www.anthropic.com/legal/commercial-terms), [OpenRouter](https://openrouter.ai/terms)। OpenRouter দিয়ে কথা শোনায় OpenAI, ElevenLabs বা Fish Audio-র মডেল, যেটা বাছা হয়। Gemini-র ফ্রি স্তরে পাঠানো লেখা আর আওয়াজ Google নিজেদের সেবা উন্নত করতে ব্যবহার করতে পারে, কর্মীরাও দেখতে পারে।
