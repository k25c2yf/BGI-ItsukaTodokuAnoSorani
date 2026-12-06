# 《何時到達那片天空》開源漢化

**いつか、届く、あの空に。**（簡稱何空／いつ空）

本倉庫是開源漢化組的粉向漢化補丁，提供**繁體中文**與**簡體中文**兩套資源。

原作由 [Lump of Sugar](https://www.lumpofsugar.co.jp/) 於 2007 年 1 月 26 日發售，使用舊版 BGI／Ethornell 引擎（約 1.66），類型為 18 禁戀愛冒險（ノベル式天体観測シネマNVL）。本專案與原廠沒有合作關係。

漢化（劇本、系統、圖片）已於 2026 年 12 月 5 日宣佈完成，並已通過測試。

## 年齡分級（18+）

本作品與本補丁含有成人內容。若你未滿 18 歲，或未達你所在地區的法定成年年齡，請勿瀏覽或下載本倉庫。

## 請自備正版遊戲

這是給**已經購買正版**的玩家使用的漢化資源，不能代替遊戲本體。

- 請自行準備正版遊戲的資料（語音、未修改的系統檔、其餘原版資源等）。
- 本倉庫**不提供、也不轉載**遊戲本體的下載連結。
- 請勿將本補丁用於未購買正版的遊戲資料，亦請勿把正版遊戲本體連同補丁一併散佈。
- 本補丁免費、非賣品。遊戲著作權屬於 Lump of Sugar。

## 目錄說明

資料夾名稱沿用歷史路徑，**劇本正文是 UTF-8**，並不是 Big5 或 GBK 編碼。

| 路徑 | 說明 |
|------|------|
| `big5/` | 繁中劇本 txt（196 檔：`Scenario0000`–`0193`、`mainscript`、`ScenarioDB`） |
| `gbk/` | 簡中劇本 txt（檔數與結構與繁中對齊） |
| `jp/` | 日文原文劇本（對照用） |
| `source/` | 編譯用原版腳本 bin（含 `BitmapNameDB`） |
| `BIG5PIC/` | 繁中圖片（CompressedBG，436 張） |
| `GBPIC/` | 簡中圖片（CompressedBG，436 張，檔名與繁中相同） |
| `jppic/` | 日文原圖／工作用 PNG |
| `sysprg_big5/` | 漢化用系統 `_bp`（見下） |
| `outputbig5.bat` | 編譯並打包繁中，輸出到 `outputbig5\` |
| `outputgb.bat` | 編譯並打包簡中，輸出到 `outputgbk\` |
| `cleanout.bat` | 刪除 `outputbig5`、`outputgbk`、`temp` |
| `BGIScriptImporter.py` | 章節／`mainscript` 編譯器 |
| `scenariodb_tool.py` | 編譯 `ScenarioDB`（不要用章節編譯器處理此檔） |
| `apply_voice_align.py`、`sites.tsv` | 編譯後為語音變體點寫入對齊資料 |
| `itsusora_UTF8_FIX.exe` | 專案目前使用的執行檔（見「執行檔與字型」） |

另有若干開發用工具與過程說明（例如 `ISSUES.md`、`MANIFEST.md`、GUI 工具等）。一般使用者只要在根目錄跑對應的 BAT 即可。

本倉庫同時收錄簡體中文資源：劇本在 `gbk/`，圖片在 `GBPIC/`，與繁中不同的系統字串則以 `._bp.gbk` 變體存放，由 `outputgb.bat` 複製成正式檔名。

### 系統檔

字型與視窗大小都改在 `ipl` 和系統 `_bp`，**不修改 EXE**。

- 繁中：`outputbig5.bat` 會把 `sysprg_big5` 裡的 `scrmsg._bp`、`scrslct._bp`、`logwnd._bp`、`usdtwnd._bp`、`msgwndctrl._bp`、`userdata._bp` 複製到輸出目錄，並把 `ipl._bp.big5` 複製為 `ipl._bp`。
- 簡中：若系統字串需與繁中不同，倉庫以同名 `._bp.gbk` 變體保存。`outputgb.bat` 會把 `scrmsg._bp.gbk`、`scrslct._bp.gbk`、`logwnd._bp.gbk`、`ipl._bp.gbk` 複製成輸出目錄裡的正式檔名（`scrmsg._bp` 等）。`usdtwnd._bp`、`msgwndctrl._bp`、`userdata._bp` 兩套打包共用同一份。
- 視窗標題：繁中為「何時到達那片天空」，簡中為「终有一日愿遂彼空」。載入時由 `ipl` 將客戶區設為 1280×960。
- 繁中 `ipl` 登錄 Microsoft JhengHei（微軟正黑體）為字型編號 2；簡中 `ipl` 登錄 Microsoft YaHei（微軟雅黑）為字型編號 2。`msgwndctrl`／`userdata` 等把對白窗與預設字型改為編號 2。
- 其餘未收進本倉庫的系統檔，仍由你正版遊戲裡的 `sysprg.arc`／`system.arc` 提供。輸出目錄中的 `ipl._bp` 會覆寫 `system.arc` 的對應檔；上述 `_bp` 會覆寫 `sysprg.arc` 的對應檔。

## 如何打包

需要已安裝 **Python 3**，且命令列可執行 `python`。請在 **Windows**（或可執行這些 `.bat` 的環境）於**倉庫根目錄**執行。編譯腳本只使用 Python 標準庫，不必另外安裝套件。

**繁中：** 執行 `outputbig5.bat`。

**簡中：** 執行 `outputgb.bat`。

BAT 實際順序如下：

1. 建立 `outputbig5` 或 `outputgbk`，以及 `temp`。
2. 以 `BGIScriptImporter.py` 逐檔編譯 `Scenario0000`–`Scenario0193` 與 `mainscript`（繁中讀 `big5\`，簡中讀 `gbk\`），寫入 `temp\`。
3. 以 `scenariodb_tool.py apply ... --enc utf-8` 編譯 `ScenarioDB`。
4. 將 `temp\*.*` 複製到輸出目錄。
5. 執行 `apply_voice_align.py`，把已對齊的語音變體寫入輸出目錄。不要在此之後再把整個 `temp` 蓋回輸出目錄，否則對齊結果會被未對齊檔覆寫。
6. 複製上述系統檔與 `source\BitmapNameDB`。
7. 將 `BIG5PIC`（繁中）或 `GBPIC`（簡中）中的圖片複製到輸出目錄。
8. 暫停等待確認。

編譯完成後，輸出目錄會有編譯後劇本、系統 `_bp`、圖片與 `BitmapNameDB`。可用 `cleanout.bat` 刪除 `temp` 與輸出目錄，再重新打包。

## 與正版遊戲合併

請先安裝或備妥**你自己的正版遊戲**。將 BAT 產生的輸出檔案放到遊戲目錄，讓引擎載入這些漢化資源；語音與其他未改動的資料則繼續使用正版安裝中的檔案。

本專案不以修改 EXE 來更換字型或視窗大小，也請不要為了改標題或字型而去改執行檔。倉庫附有 Enigma Virtual Box 等工具，供你在自己的正版複本上打包時使用。本說明不提供、也不協助散佈帶有遊戲本體的整合包。

## 執行檔與字型

- 劇本為 UTF-8。專案目前使用的執行檔為 `itsusora_UTF8_FIX.exe`，並且**不再修改此檔**（md5 `5d560252325004f76876238065fda51d`）。請配合你持有的正版遊戲資料使用。
- 請先安裝對應字型：繁中為 Microsoft JhengHei（微軟正黑體），簡中為 Microsoft YaHei（微軟雅黑）。若在 Wine 下執行，請自行把對應字型檔放入字型目錄。
- 若畫面仍顯示舊字型或方框，可刪除遊戲目錄裡舊的 `BGI.gdb` 後再啟動，以免沿用字型快取。
- 繁中與簡中的 `ipl` 不可混用。

## 譯文說明

對白與旁白以港台通用繁體撰寫，再轉寫為簡體中文版。說話人行保留日文系統人名；每行開頭的 `●ID●`、Ruby 讀音與引擎控制碼均予保留。

## 著作權

- 原作《いつか、届く、あの空に。》及其圖像、音樂、語音、程式等著作權，屬於 Lump of Sugar。謹此致謝原作者。
- 本倉庫為粉向、非官方、非商業的漢化補丁。本倉庫根目錄目前沒有 LICENSE 檔，本文亦不另行宣告授權條款。
- 中文譯文由本開源漢化整理；使用時請尊重原作與譯者，勿用於商業販售。

## 維護

倉庫：<https://github.com/k25c2yf/BGI-ItsukaTodokuAnoSorani>

本說明依 2026 年 12 月 5 日（香港時間）倉庫 `main` 分支現況撰寫。
