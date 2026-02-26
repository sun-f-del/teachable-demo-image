# Teachable Machine Image Demo（No Webcam）

快速開始：

1. 在 Teachable Machine（https://teachablemachine.withgoogle.com/）建立影像模型，點選 Export → Download，下載並解壓。
2. 將解壓後的資料夾重新命名為 `my_model`，並放在與 `index.html` 同一資料夾下（`teachable-demo`）。
3. 在該資料夾啟動簡單伺服器（避免直接開檔案造成載入或 CORS 問題）：

```powershell
# 切換到資料夾（依你的環境調整）
cd C:\YuhongProgram\teachable-demo

# 使用 Python 3（簡單、跨平台）
python -m http.server 8000

# 或使用 Node 的 http-server（若有 npm）
npx http-server -p 8000
```

4. 開啟瀏覽器並前往 `http://localhost:8000/`，模型會自動載入。

注意：若部署於遠端，請確認 CORS 與 HTTPS 設定。

Run via VS Code Tasks
---------------------

此專案內已設定 VS Code 的 Tasks，可直接啟動本地伺服器並開啟瀏覽器：

- `Start Python HTTP Server`：使用 Python 3 啟動伺服器（port 8000）
- `Start http-server (npm)`：使用 Node 的 http-server 啟動伺服器（port 8000）
- `Open in Browser`：開啟 `http://localhost:8000`
- `Start Server And Open`：先啟動伺服器，再開啟瀏覽器

在 VS Code 中執行：

1. 打開 Command Palette（Ctrl+Shift+P）→ 輸入 `Run Task` → 選擇 `Start Server And Open`。
2. 或於左下角「管理」→「Tasks」直接點選對應任務。

若你偏好手動執行，也可使用以下指令：

```powershell
# 使用 Python
python -m http.server 8000

# 或使用 npm 的 http-server
npx http-server -c-1 . -p 8000
```

模型來源與切換
--------------

目前的 [index.html](index.html) 預設載入雲端分享模型：

- 變數 `MODEL_BASE` 指向 Teachable Machine 的分享連結（如 `https://teachablemachine.withgoogle.com/models/XXXX/`）。
- 若改用本機匯出模型，請將 `my_model` 資料夾放在同層，並把 `MODEL_BASE` 改為 `./my_model/`（注意最後的斜線）：

```html
<script>
	const MODEL_BASE = './my_model/';
	// 其餘程式碼不變
</script>
```

然後重新整理頁面（或重啟伺服器）。

頁面操作流程
------------

1. 模型自動載入。
2. 依「類別」區塊上傳各類的樣本圖片（可多張）。
3. 點「執行類別分析」：系統會計算每類平均 softmax 向量、Top‑1 準確率，並列出類別兩兩相似度。
4. 顯示「混淆矩陣」與匯出 CSV：類別分析完成後可產出真實 vs 預測的矩陣，並匯出 `class_analysis.csv`。
5. 上傳「目標比對」圖片：會顯示與各類別原型的相似度；在「與全部類別比」模式下，百分比正規化後總和為 100%。
