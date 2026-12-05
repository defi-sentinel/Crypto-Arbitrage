# Crypto Arbitrage Lab（链上与跨市场套利实验室）— by DeFi Sentinel

[English](./README.md) | [中文](./README_ZH.md)

开源的链上套利研究脚本、价差监控工具与底层机制拆解，覆盖 **预测市场、衍生品、链上 MEV、DeFi 结构化机制及 RWA 跨市场套利**。

由 **DeFi Sentinel（DeFi 守护者）** 维护，用可复现的代码、真实盘口数据测算以及完整的成本账本（Gas、滑点、延迟、资金占用），还原每一类套利策略的真实可行性与边界。

---

## 关注与交流

| 平台 | 链接 |
| :--- | :--- |
| 🌐 **官方网站** | [defisentinel.org](https://www.defisentinel.org/) |
| 💬 **Telegram 交流群** | [加入 Telegram 社群](https://t.me/+CBj7YNr3fuYzNWQx) |
| 𝕏 **X (Twitter)** | [@TheDeFiSentinel](https://x.com/TheDeFiSentinel) |
| 📱 **微信视频号** | [点击进入微信视频号](https://weixin.qq.com/sph/AKlhuigGKw) |
| 📺 **哔哩哔哩 (Bilibili)** | [DeFi Sentinel B站主页](https://space.bilibili.com/3546736461089160) |
| ▶️ **YouTube (中文)** | [@DeFisentinelZH](https://www.youtube.com/@DeFisentinelZH) |
| ▶️ **YouTube (英文)** | [@DeFi-Sentinel](https://www.youtube.com/@DeFi-Sentinel) |
| 🎵 **TikTok** | [@defi.sentinel](https://www.tiktok.com/@defi.sentinel) |
| 💻 **GitHub 主页** | [github.com/defi-sentinel](https://github.com/defi-sentinel) |
| 📧 **商务 / 技术合作** | [thedefisentinel@gmail.com](mailto:thedefisentinel@gmail.com) |

---

## 研究模块规划

1. **预测市场与衍生品**：Polymarket `YES + NO = 1`、Polymarket vs. Kalshi、期权与二元合约曲度套利、期现套利、Pendle Boros 四腿套利、Pendle 展期套利、NegRisk 多选项互斥套利、跨所永续资金费率、盘前与 TGE 套利。
2. **链上 MEV 与底层执行**：Solana Backrun、DEX-DEX 原子套利、CEX-DEX 搬砖、跨链套利、借贷清算、JIT 流动性、预言机延迟、Intent/Solver 荷兰拍、协议 Keeper/Harvest 公益打赏机器人。
3. **DeFi 机制与结构化收益**：DeFi Vault 净值套利、官方铸造/赎回套利、DEX 池与官方 PSM 池套利、稳定币微脱锚循环、积分/空投对冲套利、veToken 贿选套利、链上借币打新套利。
4. **RWA 与传统金融跨界**：RWA 一二级市场套利、跨交易所 RWA 价差、分红除息差时套利、传统市场周末休市定价偏差、非美元稳定币汇差套利。

---

## 目录结构

```text
Crypto-Arbitrage/
├── README.md        # 英文说明文档
├── README_ZH.md     # 中文说明文档
└── test/            # 同步验证与示例脚本
    └── hello_world.py
```

---

## 快速运行

```bash
python test/hello_world.py
```

---

## 免责声明

本仓库中的所有代码、脚本与数据研究仅供**技术学习、工程实验与金融数据研究**使用，不构成任何投资或交易建议。链上交互与市场套利存在本金损失、智能合约漏洞及执行失败等风险，请自行评估并承担全部责任。
