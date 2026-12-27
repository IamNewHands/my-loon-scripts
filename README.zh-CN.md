# my-loon-scripts

个人自用 Loon 插件/脚本合集。

## 目录

| 插件 | 说明 | 导入 |
|------|------|------|
| **节点检测工具** | 入口落地、地理位置、流媒体解锁、风险评分 4 个独立脚本 | [📥](https://raw.githubusercontent.com/IamNewHands/my-loon-scripts/main/loon/ipquality/ipquality.lpx) |
| **拼多多打卡 + 贴吧签到** | 拼多多抓 CK/打卡/消费券点亮 + 贴吧抓 Cookie/多账户签到（同一插件内分别开关与配置时间，默认 08:18 / 09:30） | [📥](https://raw.githubusercontent.com/IamNewHands/my-loon-scripts/main/loon/checkin/checkin.lpx) |
| **中国联通 · 净化与签到** | 联通 App 去广告净化 + 每日多账号自动签到；底栏「商城」「权益」替换为「签到」「通通客服」；内置 10 个开关 | [📥](https://raw.githubusercontent.com/IamNewHands/my-loon-scripts/main/loon/unicom/unicom.lpx) |

> 📥 列点击即可在 Loon 中一键导入插件。

## 使用方法

1. 在 Loon 中点击上方表格中的 📥 链接，自动导入插件
2. 在节点或策略组页面长按目标节点，选择对应功能运行

## 仓库结构

```
my-loon-scripts/
├── README.md
├── README.zh-CN.md
└── loon/
    ├── ipquality/
    │   ├── README.md
    │   ├── ipquality.lpx      # 插件定义（4个脚本）
    │   ├── entry-exit.js      # 入口落地查询
    │   ├── location.js        # 地理位置查询
    │   ├── unlock.js          # 节点解锁查询
    │   └── risk.js            # 风险评分查询
    └── checkin/
        ├── checkin.lpx         # 插件定义（拼多多 + 贴吧，可分别开关与配置时间）
        ├── pdddk.js            # 拼多多打卡与消费券点亮脚本
        └── tieba_signin.js     # 百度贴吧抓 Cookie 与每日签到脚本
```