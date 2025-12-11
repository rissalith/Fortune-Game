# Fortune Game Library

MaxGamer平台的游戏库，按平台组织游戏内容。

## 📁 目录结构

```
Fortune-Game/
├── douyin/              # 抖音平台游戏
│   └── fortune-game/    # 财富转盘游戏
│       ├── backend/     # 后端代码  
│       └── frontend/    # 前端代码
├── tiktok/              # TikTok平台游戏
│   └── fortune-game/    # 财富转盘游戏
│       ├── backend/
│       └── frontend/
└── twitch/              # Twitch平台游戏
    ├── fortune-game/    # 财富转盘游戏
    │   ├── backend/
    │   └── frontend/
    └── fortune-game-twitch/  # Twitch专属版本
        ├── backend/
        └── frontend/
```

## 🔐 环境变量配置

游戏需要以下环境变量：

```bash
# AI Agent API Key (通过GitHub Secrets的FORTUNE_GAME_AIAGENT_API提供)
DEEPSEEK_API_KEY=your-api-key-here

# Flask Secret Key
SECRET_KEY=your-secret-key-here
```

## 🚀 快速开始

详见各游戏目录下的 README 文件。

## 📜 许可证

MIT License
