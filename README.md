# myloki - Grafana & Loki Monitoring Stack
這是一個通用的輕量化日誌監控方案。透過 Docker 快速部署 Grafana 與 Loki，為任何支援結構化日誌（Structured Logging）推送的應用程式提供中心化的日誌聚合、查詢與視覺化分析能力。

## 核心組件
- **Grafana**: 提供強大的日誌查詢 UI、指標監控看板與報警功能。
- **Loki**: 由 Grafana Labs 開發，專為雲原生設計的日誌聚合系統。為索引日誌標籤（Labels），具備極高的儲存效率與擴展性。

## Getting Started
請確保本機已安裝 Docker 與 Docker Desktop。

1. Clone 專案
```bash
git clone https://github.com/JiaYingDai/myloki.git
```
2. 啟動容器
```bash
cd myloki
docker-compose up -d
```
3. 進入 Grafana 監控面板
- 網址：http://localhost:3000

## 服務端點
| 服務名稱 | 外部 Port (Host) | 內部 URL (Docker Network) | 說明 |
| :--- | :--- | :--- | :--- |
| **Grafana** | `3000` | - | 監控與視覺化控制台 |
| **Loki** | `3100` | `http://loki:3100` | 日誌接收端點 (Push API) |

## 如何推送日誌？
本系統具備高度相容性，任何支援 Loki API 的客戶端均可推送日誌：
- .NET (Serilog): 使用 Serilog.Sinks.GrafanaLoki。
- Node.js (Winston): 使用 winston-loki。
- Python: 使用 python-logging-loki。
- System Logs: 搭配 Promtail 收集伺服器檔案日誌。

## 在 Grafana 查看日誌
1. 進入 Grafana 
2. 加入新的 loki data source
- 點擊 "Connections" -> "Data sources" -> "Add new data source"
- **Choose a data source type** 輸入 **"Loki"**
- 自行決定 Data source 名稱，需不需要 Authentication 等
- **Connection URL** 輸入 **http://loki:3100**
- Save & test
3. 點擊 左側欄 的 **Explore**，下拉選單找到剛剛建立的 data source，選擇查詢區間等，即可按下 **"Run query"** 查詢 Log
