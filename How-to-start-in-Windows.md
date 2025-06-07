# React 開發環境指令說明

## 前置需求安裝

### 1. 安裝 Node.js
- 前往 [Node.js 官網](https://nodejs.org/)
- 下載 LTS 版本（推薦穩定版）
- 執行安裝程式，一路按「下一步」即可
- Node.js 會自動包含 npm（套件管理工具）

### 2. 驗證安裝成功
```bash
node --version
npm --version
```

## 初次設定指令（只需執行一次）

### 1. 設定 PowerShell 執行政策
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### 2. 建立 React 專案
```bash
npx create-react-app .
```

### 3. 啟動開發伺服器
```bash
npm start
```

---

## 日常開發流程

### 停止開發伺服器
```bash
Ctrl + C
```

### 切換到專案目錄
```bash
cd D:\Project\AP_CSA_Practice\website-frontend
```

### 重新啟動開發
```bash
npm start
```

---

## 常用檢查指令

### 查看當前目錄
```bash
pwd
ls
dir
```

### 查看專案結構
```bash
tree /f
```

---

## 故障排除指令

### 清除 npm 快取
```bash
npm cache clean --force
```

### 重新安裝依賴
```bash
rm -rf node_modules
npm install
```

### 指定其他端口啟動
```bash
set PORT=3001 && npm start
```

### 查看端口使用情況
```bash
netstat -ano | findstr :3000
```

---

## 快速開發流程

```bash
# 1. 開啟終端機
# 2. 切換到專案目錄
cd D:\Project\AP_CSA_Practice\website-frontend

# 3. 啟動開發伺服器 
# 網址是: http://localhost:3000
npm start

# 4. 開發完成後停止伺服器
# 按 Ctrl + C
```

---

## 重要提醒

- ✅ `Set-ExecutionPolicy` - **只需執行一次**
- ✅ `npx create-react-app` - **只需執行一次**
- 🔄 `npm start` - **每次開發都需要執行**
- 🔄 `Ctrl + C` - **每次結束開發都需要執行**
