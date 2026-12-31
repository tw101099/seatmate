<img src="icon.png" width="96" alt="同席的圖示">

# 同席 Seatmate

坐在你旁邊、跟你同一邊的會議助手。即時字幕、翻譯、術語小卡，也幫你想怎麼回。**全程在你的電腦上跑，會議內容不會傳出去。**

## 能做什麼

- **線上會議**：讀電腦正在播的聲音（Zoom、Google Meet、Teams 都可以），不用邀請機器人進會議。喇叭靜音或戴耳機也能用。
- **實體會議**：用麥克風收音，開始後縮成角落一個小視窗。
- **看影片**：字幕浮在影片上，可以收藏句子、解釋句子，適合學外語。
- 可以指定會議講的語言，也可以讓它自動判斷；結束後可以接著同一場繼續。
- 外語自動翻成繁體中文；聽到術語跳出白話解釋；對方用了會議話術時提醒你；結束後自動存逐字稿和字幕檔。

## 安裝

需要 64 位元 Windows 11，建議 16 GB 以上記憶體。不需要顯示卡。

1. 到 [**Releases**](https://github.com/tw101099/seatmate/releases/latest) 下載 `Seatmate-win64.zip`，再到 [Google 的模型頁面](https://huggingface.co/google/gemma-4-E2B-it-qat-q4_0-gguf) 下載 `gemma-4-E2B_q4_0-it.gguf`（3.4 GB）。
2. 把 zip 解壓縮，會得到一個 `Seatmate` 資料夾。請放在自己能存檔的地方（例如 `D:\`），不要放 `C:\Program Files`。
3. 把 `.gguf` 檔放進 `Seatmate` 裡的 `models` 資料夾。
4. 點 `同席.exe`。

第一次開啟時，Windows 可能顯示「已保護您的電腦」，因為這個程式沒有數位簽章。按「其他資訊」→「仍要執行」。

防毒軟體也可能因為沒見過而攔下 `runtime\llama.cpp\llama-server.exe`，這時翻譯和回話建議會不能用。它是 [llama.cpp 官方 b13435 版](https://github.com/ggml-org/llama.cpp/releases/tag/b13435)的原檔，SHA-256 是 `5112dd775d8689f0fb4383c5353db9ac1e652ef98639b82b508fc306df721c4e`，可以自己核對。公司管理的電腦請先問資訊部門。

## 使用前要知道

- 語言模型是 Google 的 Gemma 4 E2B，採用 Apache License 2.0。
- 錄音、錄影或記錄會議前，請讓與會者知道，並遵守當地法律和公司規定。
- 辨識、翻譯和提醒都可能出錯，尤其是數字和人名，重要內容請對照原文。
- 程式依現狀提供，沒有保固。

## 授權

第三方元件的清單與授權全文在 [`licenses`](licenses/README.txt)，下載的壓縮檔裡也有一份。
