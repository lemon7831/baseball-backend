# 設定資料庫環境變數

$env:DATABASE_URL="你的資料庫連結"

# 啟動服務

uvicorn main:app --reload --port 9000
