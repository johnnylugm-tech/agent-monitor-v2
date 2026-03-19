# Agent Monitor v2

> 輕量級 AI Agent 監控系統

![Version](https://img.shields.io/badge/version-2.0.0-blue)
![Python](https://img.shields.io/badge/python-3.8+-green)

---

## ✨ 功能特色

| 功能 | 說明 |
|------|------|
| **健康評分** | 0-100 分即時評估 |
| **成本追蹤** | 每日/每週/月度成本 |
| **警報系統** | 即時警報通知 |
| **Failover 監控** | 自動備援狀態追蹤 |
| **journey 追蹤** | Agent 執行路徑記錄 |
| **根因分析** | 問題根因診斷 |

---

## 📦 安裝

```bash
git clone https://github.com/johnnylugm-tech/agent-monitor-v2.git
cd agent-monitor-v2
pip install -r requirements.txt
```

---

## 🚀 使用

```bash
# 基本監控
python -m monitor.health

# 成本追蹤
python -m monitor.cost_tracker

# 警報
python -m monitor.alerts_v2
```

---

## 📁 模組

| 模組 | 功能 |
|------|------|
| `health_score.py` | 健康評分引擎 |
| `cost_tracker.py` | 成本追蹤 |
| `alerts_v2.py` | 警報系統 |
| `journey_tracker.py` | journey 追蹤 |
| `unified_dashboard.py` | 統一儀表板 |

---

## 版本

- **v2.0.0** - 輕量版 (本版本)
- **v3.0.0** - 完整版 (需要更多依賴)

---

## License

MIT
