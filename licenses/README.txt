同席用到的第三方元件與授權
==========================

這個資料夾附上各元件的授權全文。各元件的著作權屬於原作者，條款以各自的授權為準。

一、模型
- Gemma 4 E2B、Gemma 4 26B-A4B（都是 Google 官方的 QAT Q4_0 GGUF；未修改）：Apache License 2.0。即時翻譯用 E2B；會後檢討用 26B，要自己下載
  全文：Apache 2.0 的條款跟 flatbuffers-LICENSE.txt 相同
  來源：https://huggingface.co/google/gemma-4-E2B-it-qat-q4_0-gguf 、https://huggingface.co/google/gemma-4-26B-A4B-it-qat-q4_0-gguf
- faster-whisper-small（由 OpenAI Whisper small 轉換；未修改）：MIT
  全文：faster-whisper-LICENSE.txt、openai-whisper-LICENSE.txt
  來源：https://huggingface.co/Systran/faster-whisper-small

二、獨立執行的程式
- FFmpeg（runtime\ffmpeg\ffmpeg.exe，N-124716-g054dffd133-20260531，未修改）：GNU GPL 第 3 版或更新版本
  全文：ffmpeg-GPLv3.txt
  原始碼：https://github.com/FFmpeg/FFmpeg/tree/054dffd133
  建置腳本與所含函式庫的來源：https://github.com/yt-dlp/FFmpeg-Builds/releases/tag/autobuild-2026-05-31-15-28
  同席只把它當成另一個程式來執行，沒有連結它的程式碼。可以刪掉或換成自己的 ffmpeg.exe；沒有它時不能錄影和截圖。
- llama.cpp（runtime\llama.cpp）：MIT
  全文：llama.cpp-LICENSE.txt。其中 libomp.dll 的授權在 runtime\llama.cpp\LICENSE-LLVM-OpenMP
  來源：https://github.com/ggml-org/llama.cpp

三、Python 與套件
- Python 3.11：PSF License，全文在 python\LICENSE.txt
- 各套件：授權全文在 python\Lib\site-packages 裡各自的 *.dist-info 資料夾。
  套件本身沒有附全文的，放在這裡：
    ctranslate2（MIT）、proxy_tools（BSD）、flatbuffers（Apache 2.0）、tokenizers（Apache 2.0）
- python\Lib\site-packages\av 是同席自己寫的空殼，不是 PyAV。原本的 PyAV 沒有放進來。

四、微軟的執行元件
- msvcp140.dll、msvcp140_1.dll、vcruntime140.dll、vcruntime140_1.dll、vcomp140.dll：
  Microsoft Visual C++ 可轉散發套件的元件，依微軟的條款散布，未修改。
