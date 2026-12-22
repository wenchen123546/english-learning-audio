# english-learning-audio

[英文學習系統](https://github.com/wenchen123546/english-learning) 的所有音檔，以 GitHub Pages 提供給網站播放（網站本身在 Vercel，音檔放這裡就不佔 Vercel 的流量與部署空間）。

## `audio/`：單字與模擬考的預錄語音

- `audio/p<包號>-<雜湊>.mp3`＋`.json`：64 包，每包是很多段完整 MP3 接在一起，`.json` 是索引（片段編號 → [位置, 長度]）；網站用 Range 請求只抓需要的那一段
- 用 [Piper](https://github.com/rhasspy/piper)（MIT）產生，用到四個聲音，授權依 [rhasspy/piper-voices](https://huggingface.co/rhasspy/piper-voices) 各聲音的 MODEL_CARD（2026-12 查）：
  - en_US-lessac-medium（美式女聲）：[Blizzard 2013 研究授權](https://www.cstr.ed.ac.uk/projects/blizzard/2013/lessac_blizzard2013/license.html)，只限研究用途、不可商用
  - en_GB-alan-medium（英式男聲）：Mycroft AI 保留所有權利，不可商用
  - en_US-joe-medium（美式男聲）：CC0
  - en_GB-cori-medium（英式女聲）：CC BY 4.0，[Hi-Fi Multi-Speaker English TTS Dataset](https://www.openslr.org/109/)（NVIDIA），朗讀者 Cori Samuel（LibriVox）
- 由主專案的 `tools/gen_audio.js` 產生，直接寫進這個資料夾（主專案和這個 repo 要放在同一層資料夾）；檔名含內容雜湊，內容變了檔名就會變

## `cap/`：會考聽力歷屆試題錄音

- `cap/<年>/<題號>.mp3`：國中教育會考英語聽力，每題一個檔（102 年只有一整段錄音：`cap/102/all.mp3`；109 年因疫情沒有考聽力）
- 來源：國中教育會考網站（心理與教育測驗研究發展中心）公布的歷屆聽力語音檔，轉成單聲道 40 kbps、去掉頭尾靜音
- 依《著作權法》第 9 條，依法令舉行之各類考試試題不得為著作權之標的

由主專案的 `tools/build_past_cap_listen.js` 產生。

## `dict/`：KK 音標用的發音字典

- `dict/cmudict.dict`：[CMU 發音字典](https://github.com/cmusphinx/cmudict)（美式發音，BSD 授權，見 `LICENSE-cmudict`），原檔
- `dict/ecdict-phonetic.tsv`：[ECDICT](https://github.com/skywind3000/ECDICT)（MIT 授權，見 `LICENSE-ecdict`）只取「單字<Tab>音標」兩欄（原檔 66 MB → 3 MB），CMU 沒收錄的字用它補
- 主專案的 `tools/build_kk.js` 讀這裡的字典產生網站的 `js/kk.js`；網站本身不會抓這些檔案
- ECDICT 更新時：下載新的 `ecdict.csv`，在主專案執行 `node tools/build_kk.js --slim <ecdict.csv>`
