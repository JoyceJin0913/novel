# Novel - 互动文游

## 简介

Novel 是一款互动文字游戏（Interactive Fiction），玩家通过阅读剧情文本并做出选择来推动故事发展。每一个选择都将影响故事走向，带来截然不同的结局与体验。

## 游戏特色

- **多分支剧情**：丰富的故事线与分支选项，每次游玩都能体验不同的剧情走向
- **多结局系统**：你的选择决定命运，解锁各种不同结局
- **沉浸式叙事**：精心编写的文字剧情，带来身临其境的阅读体验
- **角色互动**：与故事中的角色建立关系，你的态度将影响他们的命运
- **存档与回溯**：随时保存进度，也可以回溯到关键节点重新选择

## 玩法说明

1. 阅读当前场景的文字描述
2. 在给定的选项中做出选择
3. 你的选择将推动剧情向不同方向发展
4. 探索不同路线，发现隐藏剧情与结局

## 技术栈

- 前端：HTML / CSS / JavaScript
- 剧情引擎：基于节点的故事树结构
- 数据存储：本地存储（LocalStorage）

## 快速开始

```bash
# 克隆项目
git clone https://github.com/your-username/novel.git

# 进入项目目录
cd novel

# 打开游戏
open index.html
```

## 项目结构

```
novel/
├── index.html          # 游戏主页面
├── css/
│   └── style.css       # 样式文件
├── js/
│   ├── engine.js       # 剧情引擎
│   └── main.js         # 主逻辑
├── stories/
│   └── chapter1.json   # 剧情数据
└── novel.md            # 项目说明
```

## 贡献指南

欢迎贡献新的剧情章节或改进游戏体验！

1. Fork 本仓库
2. 创建新的分支（`git checkout -b feature/new-chapter`）
3. 提交你的修改（`git commit -m 'Add new chapter'`）
4. 推送到分支（`git push origin feature/new-chapter`）
5. 创建 Pull Request

## 许可证

MIT License
