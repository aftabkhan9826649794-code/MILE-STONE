# 🛠️ CAMPUS MATRIX - Master Terminal Command Manual

**Project Root:** `c:\Users\Aftab Khan\Desktop\MILE-STONE`  
**Brand:** CAMPUS MATRIX - Universal Institutional Operating System  
**OS Platform:** Windows (PowerShell / CMD) & Linux Ready

Yeh document aapke daily development, server running, testing, building, aur process management ke liye sabhi commands ka complete single-point guide hai.

---

## 📑 Quick Navigation
1. [All-in-One Multi-Tier Launchers](#1-all-in-one-multi-tier-launchers)
2. [Process Kill & Port Free Commands](#2-process-kill--port-free-commands)
3. [Frontend Development Commands (Vite + React)](#3-frontend-development-commands)
4. [Golang Master Gateway Commands (Port 8080)](#4-golang-master-gateway-commands)
5. [Rust Core Security Vault Commands (Port 50051)](#5-rust-core-security-vault-commands)
6. [Node.js Business API Commands (Port 8081 / 8082)](#6-nodejs-business-api-commands)
7. [Python Meta NLLB-200 AI Service (Port 8000)](#7-python-meta-nllb-200-ai-service)
8. [Health Check & Verification URLs](#8-health-check--verification-urls)

---

## 1. All-in-One Multi-Tier Launchers

Aap root directory se seedhe batch files run kar sakte hain:

### A. Full 4-Tier Hybrid Cluster (Sabse Best & Recommended)
Sabhi 4 backend engines (Go + Node + Python + Rust) aur React Frontend ko ek saath run karta hai:
```powershell
.\start_all_servers.bat
```
*Alternate Gateway Launcher:*
```powershell
.\START-MILESTONE.bat
```

### B. Single-Window Lightweight Local Mode
Sirf Node.js API (Port 8081) aur Vite Frontend ko ek hi terminal window me run karta hai (Go Gateway bypass):
```powershell
.\START-LOCAL.bat
```

### C. Administrator Privileged Launcher
Windows administrator elevation ke saath saare services start karta hai:
```powershell
.\START-ADMIN.bat
```

---

## 2. Process Kill & Port Free Commands

Agar koi port (8080, 8081, 50051, 8000, 5173) atka ho ya saare servers ek saath band karne hon:

### A. Fast Process Name Kill (PowerShell / CMD)
```powershell
taskkill /F /IM node.exe /IM gateway.exe /IM core-rust-vault.exe /T
```

### B. Specific Port Targeted Kill (PowerShell)
Agar koi specific port manually free karna ho:
```powershell
Get-NetTCPConnection -LocalPort 8080,8081,50051,8000,5173 -ErrorAction SilentlyContinue | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
```

### C. Active Port Status Check (Check kya chal raha hai)
```powershell
netstat -ano | findstr "8080 8081 50051 8000 5173"
```

---

## 3. Frontend Development Commands

Root directory se `frontend` folder me enter karein:
```powershell
cd "c:\Users\Aftab Khan\Desktop\MILE-STONE\frontend"
```

### A. Run Vite Dev Server (Gateway Mode - Port 8080 proxy)
```powershell
npm run dev
```
*URL:* `http://localhost:5173`

### B. Run Vite Dev Server (Local Mode - Direct Node 8081 proxy)
```powershell
npm run dev:local
```

### C. Production Build & Lint Test
```powershell
# Production bundle build karein (Zero warnings check)
npm run build

# Code linting check karein
npm run lint

# Lint errors auto-fix karein
npm run lint:fix

# Preview built production dist locally
npm run preview
```

---

## 4. Golang Master Gateway Commands

Folder location: `gateway-go`
```powershell
cd "c:\Users\Aftab Khan\Desktop\MILE-STONE\gateway-go"
```

### A. Check Code Syntax & Vet
```powershell
go vet ./...
```

### B. Compile & Build Gateway Executable
```powershell
go build -o gateway.exe cmd\main.go
```

### C. Run Gateway Directly in Terminal (Port 8080)
```powershell
go run cmd\main.go
# Ya pre-compiled exe run karein:
.\gateway.exe
```

---

## 5. Rust Core Security Vault Commands

Folder location: `core-rust`
```powershell
cd "c:\Users\Aftab Khan\Desktop\MILE-STONE\core-rust"
```

### A. Fast Compile & Typecheck
```powershell
cargo check
```

### B. Build Production Binary (Optimized Release)
```powershell
cargo build --release
```
*Binary output:* `target/release/core-rust-vault.exe`

### C. Run Rust Vault in Terminal (Port 50051)
```powershell
cargo run
```

---

## 6. Node.js Business API Commands

Folder location: `services`
```powershell
cd "c:\Users\Aftab Khan\Desktop\MILE-STONE\services"
```

### A. Run Sub-Server 1 (Default Primary - Port 8081)
```powershell
$env:PORT="8081"; node server.js
```

### B. Run Sub-Server 2 (Standby Failover - Port 8082)
```powershell
$env:PORT="8082"; node server.js
```

---

## 7. Python Meta NLLB-200 AI Service

Folder location: `services`
```powershell
cd "c:\Users\Aftab Khan\Desktop\MILE-STONE\services"
```

### A. Virtual Environment Activate & Dependencies
```powershell
# Activate local venv (agar root me ho)
..\.venv\Scripts\Activate.ps1

# Install / update requirements
pip install -r ..\requirements.txt
```

### B. Run Neural AI Translation Service (Port 8000)
```powershell
python nllb_pipeline.py
```

---

## 8. Health Check & Verification URLs

Browser ya `curl` / `Invoke-RestMethod` me verify karein:

| Service | Port | Health Check URL | Description |
| :--- | :---: | :--- | :--- |
| **Go Master Gateway** | `8080` | `http://localhost:8080/api/health` | Consolidated cluster health report |
| **Node.js Business API** | `8081` | `http://localhost:8081/api/health` | Node engine & record count status |
| **Python Meta NLLB AI** | `8000` | `http://localhost:8000/health` | Model status & vocabulary size |
| **Rust Security Vault** | `50051` | `http://localhost:50051/health` | Kernel security & vault health |
| **Frontend UI** | `5173` | `http://localhost:5173` | Modern React UI |

### Quick Cluster Ping Command (PowerShell):
```powershell
Invoke-RestMethod -Uri "http://localhost:8080/api/health" | ConvertTo-Json -Depth 4
```

---

*Manual maintained for **CAMPUS MATRIX** Institutional Operating System.*
