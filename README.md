# my-loon-scripts

个人自用 Loon 插件/脚本合集。

## 目录

| 插件 | 说明 | 导入 |
|------|------|------|
| **飓风相机专业版** | 飓风相机/Lut 相机解锁专业版（拦截 /storm_auth/user/self 注入永久会员） | [📥](https://raw.githubusercontent.com/IamNewHands/my-loon-scripts/main/loon/StormCam/StormCam.plugin) |
| **Documents文件管理器** | Documents 文件管理器+解锁订阅（v8.5） | [📥](https://raw.githubusercontent.com/IamNewHands/my-loon-scripts/main/loon/Documents/Documents.plugin) |
| **GitHubPro** | GitHub 客户端解锁永久订阅（1.142.1，除 AI 功能外均可用） | [📥](https://raw.githubusercontent.com/IamNewHands/my-loon-scripts/main/loon/GitHubPro/GitHubPro.plugin) |
| **节点检测工具** | 入口落地、地理位置、流媒体解锁、风险评分 4 个独立脚本 | [📥](https://raw.githubusercontent.com/IamNewHands/my-loon-scripts/main/loon/ipquality/ipquality.lpx) |
| **拼多多打卡** | 自动抓 CK + 每日打卡与消费券点亮（默认 08:18，可在插件设置中修改） | [📥](https://raw.githubusercontent.com/IamNewHands/my-loon-scripts/main/loon/pdddk/pdddk.lpx) |
| **百度贴吧签到** | 自动抓 Cookie + 多账户每日签到（默认 09:30，可在插件设置中开关与修改时间） | [📥](https://raw.githubusercontent.com/IamNewHands/my-loon-scripts/main/loon/tieba/tieba.lpx) |

> 📥 列点击即可在 Loon 中一键导入插件。

## 使用方法

1. 在 Loon 中点击上方表格中的 📥 链接，自动导入插件
2. 在节点或策略组页面长按目标节点，选择对应功能运行

## 仓库结构

```
my-loon-scripts/
├── README.md
└── loon/
    ├── StormCam/
    │   ├── StormCam.plugin    # 飓风相机/Lut相机专业版（需 MITM base.ysjf.com）
    │   └── JS/
    │       └── StormCam.js    # 响应伪造脚本（jsjiami v7 混淆 + 反调试）
    ├── Documents/
    │   ├── Documents.plugin   # Documents 文件管理器+解锁订阅（需 MITM *.pdfexpert.com）
    │   └── JS/
    │       └── Documents.js   # 请求改写脚本（jsjiami v7 混淆，小票重放）
    ├── GitHubPro/
    │   ├── GitHubPro.plugin   # GitHub 解锁永久订阅（需 MITM api.github.com）
    │   └── GithubPro.js       # 响应改写脚本
    ├── ipquality/
    │   ├── README.md
    │   ├── ipquality.lpx      # 插件定义（4个脚本）
    │   ├── entry-exit.js      # 入口落地查询
    │   ├── location.js        # 地理位置查询
    │   ├── unlock.js          # 节点解锁查询
    │   └── risk.js            # 风险评分查询
    ├── pdddk/
    │   ├── pdddk.lpx          # 插件定义（可配置执行时间）
    │   └── pdddk.js           # 拼多多打卡与消费券点亮脚本
    └── tieba/
        ├── tieba.lpx          # 插件定义（可配置执行时间与开关）
        ├── tieba_signin.js    # 百度贴吧抓 Cookie 与每日签到脚本
        └── tieba.png          # 插件图标
```