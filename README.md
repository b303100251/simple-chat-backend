# Simple Full Stack Render Demo

這是一個簡單的前後端分離範例：網頁提供聊天介面，FastAPI 後端接收訊息並回傳對應的文字。

## 目前正在做什麼

- `frontend/` 是使用者看到的網頁，包含輸入框、送出按鈕、訊息列表與清除聊天功能。
- `backend/` 是 FastAPI API，負責接收與處理聊天訊息。
- 前端透過 `fetch()` 將使用者輸入送到後端，再把回覆顯示在頁面上。
- `.venv/` 是此專案專用的 Python 虛擬環境，避免套件影響其他專案。

## 專案結構

```text
simple-fullstack-render-demo/
├── .venv/                  # 專案專用的 Python 虛擬環境
├── backend/
│   ├── main.py              # FastAPI 應用程式與 API 路由
│   └── requirements.txt     # 後端套件清單
├── frontend/
│   ├── index.html           # 網頁結構
│   ├── style.css            # 網頁樣式
│   └── script.js            # 前端互動與 API 呼叫
└── README.md
```

## API

| 方法 | 路徑 | 用途 |
| --- | --- | --- |
| `GET` | `/` | 確認後端是否運作 |
| `POST` | `/api/message` | 接收 `{ "message": "..." }` 並回傳聊天回覆 |

後端也自動提供互動式文件：<http://127.0.0.1:8000/docs>

## 本機執行

從專案根目錄開啟 PowerShell 後，先啟用虛擬環境：

```powershell
.\.venv\Scripts\Activate.ps1
```

### 啟動後端

```powershell
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

成功後，後端會在 <http://127.0.0.1:8000> 運行。

### 啟動前端

可在 VS Code 對 `frontend/index.html` 按右鍵，選擇 **Open with Live Server**；預設通常為 <http://127.0.0.1:5500>。

也可以從專案根目錄用 Python 啟動靜態網站伺服器：

```powershell
cd frontend
python -m http.server 5500 --bind 127.0.0.1
```

## 前後端如何連接

`frontend/script.js` 目前設定：

```javascript
const API_URL = "http://127.0.0.1:8000";
```

按下 Send 後，瀏覽器會呼叫：

```text
POST http://127.0.0.1:8000/api/message
```

後端的 CORS 設定已允許前端從不同的本機連接埠呼叫 API。

## 目前本機狀態

- 前端：<http://127.0.0.1:5500>
- 後端：<http://127.0.0.1:8000>
- API 文件：<http://127.0.0.1:8000/docs>

> 以上網址只在目前電腦與伺服器程序持續運行時可使用。

## 部署到 Render

若只部署後端到 Render，請在服務設定中使用：

```text
Root Directory: backend
Build Command: pip install -r requirements.txt
Start Command: uvicorn main:app --host 0.0.0.0 --port $PORT
```

部署完成後，將 `frontend/script.js` 的 `API_URL` 改為 Render 產生的 HTTPS 網址。
