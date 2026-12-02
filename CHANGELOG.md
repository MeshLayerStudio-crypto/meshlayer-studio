# Changelog / 變更記錄

## 1.0.10

- Fixed: in the color editor, Split into parts, Suggest cuts, Check cut, Subdivide, Decimate, ear swap and tube removal failed with "Unexpected token '<' … is not valid JSON" after many edits. A long edit history made the request header too large for the local server; large parameters now travel in the request body.
- Fixed: garbled text in the AI installer window (mixed UTF-8 and system code page output), and progress bars no longer swallow the log.
- Improved: the large AI model download shows real progress (GB and MB/s) and says so if it stalls, instead of sitting at 0%. `hf_xet` is installed for faster, resumable downloads.
- Includes everything from 1.0.9.

- 修正：色彩編輯器編輯很多次之後，拆件、建議切點、檢查切法、自動細分、減面、耳朵替換與移除凸出物會出現「Unexpected token '<' … is not valid JSON」。編輯歷史太長會讓本機伺服器拒收請求標頭；現在大的參數改放在請求內容裡。
- 修正：AI 安裝視窗的亂碼（UTF-8 與系統碼頁混合），進度列也不再吞掉記錄。
- 改進：大型 AI 模型下載會顯示實際進度（GB 與 MB/s），停住時會明說，不再停在 0%。並安裝 `hf_xet` 讓下載更快、可續傳。
- 包含 1.0.9 的所有內容。

## 1.0.9

- New Record button in the color editor: captures the browser tab after a 3-second countdown and saves an mp4 (webm if the browser cannot record mp4) next to your model file. Needs Chrome or Edge; the browser asks you to allow sharing the tab.
- The Preview panel's state is saved next to the model file and restored the next time you open it.
- Color projection: a camera-tilt option for four-view images shot slightly from above (command line `--color-tilt`, default automatic), and faces that land just outside the silhouette are rescued.
- Objects: edge-aware smoothing, removal of isolated specks, and blended-color halos along color boundaries (for example window frame against glass) are folded back into the two neighboring colors.
- Fixed: button labels in the dent-scan area of the color editor were cut off.
- Fixed: AI generation now applies your memory-streaming settings (mode, GPU and RAM budgets) and writes the VRAM calibration file; before, only the model pre-download used them.
- Fixed: the settings file is written atomically, and an unreadable one is kept as `settings.json.corrupt.bak` instead of being overwritten.
- A discrete AMD Radeon card now gets its own message: AI generation still needs NVIDIA.

- 色彩編輯器新增錄影按鈕：倒數 3 秒後錄下瀏覽器分頁，存成 mp4（瀏覽器不支援 mp4 時存 webm），放在模型檔旁邊。需要 Chrome 或 Edge，瀏覽器會問你是否允許分享這個分頁。
- 預覽面板的狀態會存在模型檔旁邊，下次開啟自動還原。
- 上色投影：新增相機俯角選項（給略從上往下拍的四視圖；命令列 `--color-tilt`，預設自動），並救回投影在剪影外幾個像素的面。
- 器物：邊緣感知平滑、清掉零星雜點，色界上的混色暈（例如窗框與玻璃交界）併回兩側的顏色。
- 修正：色彩編輯器凹陷掃描區的按鈕文字被截。
- 修正：AI 生成現在會套用你設定的記憶體串流（模式、顯示卡與記憶體預算）並寫入顯卡記憶體校正檔；先前只有預先下載模型時有用到。
- 修正：設定檔改為原子寫入；讀不出來的設定檔會留成 `settings.json.corrupt.bak`，不再被直接覆蓋。
- 偵測到獨立 AMD Radeon 顯卡時顯示專屬訊息：AI 生成仍需要 NVIDIA。

## 1.0.8

- New Preview panel in the color editor (view only, exported files are unchanged): section view along X / Y / Z, show or hide parts, single-color view, exploded view, and playback (turntable, explode pulse, section sweep) with speed sliders.
- The speed test is more useful: choose 3, 8 or 15 seconds; it reports warm-up separately, the 99th-percentile frame time, dropped frames, picking cost and a plain-language verdict.
- Fixed: the color editor's language button no longer changes the main window's language.

- 色彩編輯器新增預覽面板（只改畫面，不影響輸出的檔案）：沿 X／Y／Z 剖面、零件顯示、單色檢視、爆炸圖，以及播放（轉盤旋轉、爆炸圖呼吸、剖面掃過，各有速度滑桿）。
- 速度測試更實用：可選 3、8、15 秒，暖機另外列出，並提供 99 百分位幀時間、掉格張數、選面耗時與白話結論。
- 修正：色彩編輯器的語言按鈕不再改到主視窗的語言。

## 1.0.7

- New Combine and pattern tools: import a part, scale, cut holes, mirror, array-copy and combine (union / difference / intersection); tick "Place" in the 3D view and click the model surface to put a part there.
- Roomier 3D view: collapsible multicolor section and log, an Enlarge button, a one-row toolbar that folds into a "⋯" menu on narrow windows.
- Multi-view images with gradient or shaded backgrounds are split into panels correctly; a very wide image that cannot be split now gets a clear warning.
- A clear message when the NVIDIA driver is too old for the AI engine (shows your driver version; version 560 or newer is needed).
- Optional Creality Print filament color table.
- Terms of Use and Privacy Policy v2.5.

- 新增組合與陣列工具：匯入零件、縮放、挖孔、鏡像、陣列複製，並做聯集／差集／交集；在 3D 檢視勾選「放置」後點模型表面就能放上零件。
- 3D 檢視空間更大：多色區與日誌可收合、新增「放大」、工具列一排顯示，視窗太窄時收進「⋯」選單。
- 背景有漸層或陰影的多視角圖片現在能正確分格；太寬而切不出視角的圖片會有明確警告。
- NVIDIA 驅動太舊、無法使用 AI 引擎時，直接提示並顯示目前驅動版本（需 560 版以上）。
- 選用的 Creality Print 耗材色表。
- 使用條款與隱私權政策更新為 v2.5。

## 1.0.6

- New Measure tool in the 3D viewer: click two points on the model surface to get the straight-line distance and the X / Y / Z differences.
- New base edge option (chamfer or round, size in mm, 0 = none) for the round, oval and name-plate base. The default is still a 0.8 mm chamfer; the name plate now gets it too.
- The straw hole can be round, square or hexagonal.

- 3D 檢視新增量測工具：在模型表面點兩個點，得到直線距離與 X／Y／Z 三軸差。
- 新增底座邊緣選項（倒角或圓角，大小 mm，0＝不處理），適用圓形、橢圓與銘牌底座。預設仍是 0.8 mm 倒角；銘牌現在也有。
- 吸管孔可選圓孔、方孔或六角孔。

## 1.0.5

- Fixed: the AI installer failed at the first step on computers with an older pip (for example Python 3.12.1), with "'truststore' must be installed into pip's current environment". The installer now installs truststore first and only then turns the Windows-certificate option on.
- Before installing or running AI generation, the program now checks the graphics hardware and says so up front if the NVIDIA card has under 3 GB of memory, an NVIDIA card has no driver, or the computer only has integrated Intel/AMD graphics (AI generation needs NVIDIA/CUDA; otherwise it falls back to the CPU, which is extremely slow and untested). It suggests the "Import an existing model" mode instead.
- Small graphics cards: the layer-streaming option (borrowing system memory) now also applies to Hunyuan3D-2 and Mini on the first run (before the model is downloaded), and Mini after an out-of-memory fallback; below 3 GB the mesh resolution is lowered to 256 automatically. A card with 2 GB may still be too small: even Mini used about 2.4 GB in our test.

- 修正：舊版 pip（例如 Python 3.12.1 附的）上，AI 安裝程式第一步就失敗（「'truststore' must be installed into pip's current environment」）。現在先安裝 truststore，再啟用 Windows 憑證選項。
- 安裝或執行 AI 生成前，程式會先檢查顯示硬體，並事先告知：NVIDIA 顯卡記憶體低於 3 GB、有 NVIDIA 顯卡但沒裝驅動、或只有 Intel／AMD 內建顯示卡（AI 生成需要 NVIDIA／CUDA，否則退回 CPU，極慢且未測試），並建議改用「匯入既有模型」模式。
- 小顯卡：分層串流（借用主機記憶體）現在也適用於 Hunyuan3D-2 與 Mini 的第一次執行（模型還沒下載時），以及 Mini 因記憶體不足而重試時；低於 3 GB 時網格解析度自動降到 256。2 GB 的顯卡仍可能放不下：我們實測連 Mini 也用到約 2.4 GB。

## 1.0.4

- Fixed: in Simple mode the AMS color bar (A1/A2/... filaments) was hidden after ticking "Also export multicolor 3MF"; it is shown again, and the extra color-quality options stay in Advanced mode.
- Startup check for the Microsoft Visual C++ runtime now tests `VCRUNTIME140_1.dll` directly. Older 2015-2017 runtimes are listed as installed but lack this file and make numpy fail to load ("DLL load failed"). The startup error dialog now explains this and can open Microsoft's official download page.
- `Install_VC_Runtime.bat` and the README mention this case.

- 修正：簡易模式勾選「同時輸出多色 3MF」後，AMS 色條（A1／A2… 線材）被誤藏；現在會顯示，額外的色彩品質選項仍只在進階模式出現。
- Microsoft Visual C++ 執行庫的啟動檢查改為直接測試 `VCRUNTIME140_1.dll`。舊版（2015–2017）執行庫雖登記為已安裝，卻缺這個檔案，會讓 numpy 載入失敗（「DLL load failed」）。啟動失敗對話框現在會說明這點，並可開啟 Microsoft 官方下載頁。
- `Install_VC_Runtime.bat` 與 README 補上這種情況的說明。

## 1.0.3

- If the program cannot start (for example a missing Microsoft Visual C++ runtime or a blocked numpy file), it now shows a short readable message with the likely cause and saves the full error to `startup_error.log` (in `%LOCALAPPDATA%` under the program's folder) instead of a truncated English dialog.

- 程式無法啟動時（例如缺少 Microsoft Visual C++ 執行庫或 numpy 檔案被擋），改為顯示簡短易懂的訊息與可能原因，並把完整錯誤存到 `startup_error.log`（在 `%LOCALAPPDATA%` 的程式資料夾內），不再是被截斷的英文對話框。

## 1.0.2

- Import mode: new "Mirror" option (left-right, front-back, up-down).
- New repair report (before/after counts of holes, non-manifold edges, duplicate faces, normals, stray shells); command line `--repair-report FILE`.
- Removed the optional TripoSR engine; AI image-to-3D uses Hunyuan3D only.

- 匯入模式新增「鏡像」選項（左右、前後、上下）。
- 新增修補報告（修補前後的破洞、非流形邊、重複面、法線方向、碎片殼對照）；命令列 `--repair-report 檔案`。
- 移除選用的 TripoSR 引擎，AI 圖片轉 3D 只使用 Hunyuan3D。

## 1.0.1

- Windows 11: no extra console window when starting the program (the app is now built as a windowed program).
- AI installer: pip and git now trust the Windows certificate store, which fixes "self-signed certificate" errors when antivirus or a proxy inspects HTTPS.
- AI installer: Hunyuan3D-2 and Hunyuan3D-2.1 are downloaded at tested versions instead of the latest upstream code.
- Failure messages now point to GitHub Issues.
- Third-party notices list the optional TripoSR engine (MIT).

- Windows 11：啟動程式時不再多開 command 視窗（程式改為無主控台的視窗版）。
- AI 安裝程式：pip 與 git 改用 Windows 憑證庫，修正防毒軟體或代理檢查 HTTPS 時出現的「self-signed certificate」錯誤。
- AI 安裝程式：Hunyuan3D-2 與 Hunyuan3D-2.1 改為下載測試過的固定版本，不再抓上游最新程式碼。
- 失敗訊息改為指向 GitHub Issues。
- 第三方聲明新增選用的 TripoSR 引擎（MIT）。

## 1.0

- First public release (Windows 10 / 11, 64-bit). See the Release page for the download and SHA-256.
- 第一個公開版本（Windows 10／11 64 位元）。下載與 SHA-256 見 Release 頁面。
