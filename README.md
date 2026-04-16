# xhs-search

[English](./README_EN.md) | 中文

小红书话题调研 Skill，搜索笔记和评论，进行观点聚类分析。

## 功能特点

- 按关键词搜索小红书笔记
- 获取笔记内容和评论（包括楼中楼回复）
- 按时间过滤、去重作者
- 两种输出模式：
  - `--summary`（默认）：AI 观点聚类，输出事实、观点、争议点和建议
  - `--raw`：结构化原始数据

## 依赖

- [Claude Code](https://claude.ai/code)（Pro/Max 订阅）
- [opencli](https://github.com/jackwener/opencli)（`npm install -g @jackwener/opencli`）
- Chrome 扩展已连接（运行 `opencli doctor` 验证）
- 已在 Chrome 中登录 [小红书](https://www.xiaohongshu.com)

## 安装

将 `SKILL.md` 复制到 Claude Code 的 skills 目录：

```bash
mkdir -p ~/.claude/skills/xhs-search
cp SKILL.md ~/.claude/skills/xhs-search/
```

在 Claude Code 中输入 `/xhs-search` 验证是否识别。

## 使用方法

```bash
# 基本用法（默认观点聚类）
/xhs-search Claude code 人脸验证

# 原始数据模式
/xhs-search Claude code 人脸验证 --raw

# 扩大搜索范围
/xhs-search GPT-5 发布 --days 7 --notes 10

# 更多评论
/xhs-search Cursor 评测 --comments-limit 50 --top-comments 30
```

## 参数说明

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `query` | (必填) | 搜索关键词 |
| `--days` | 2 | 时间范围（天） |
| `--search-limit` | 20 | 搜索返回笔记数 |
| `--notes` | 5 | 深入获取的笔记数 |
| `--comments-limit` | 30 | 每篇笔记拉取评论数 |
| `--top-comments` | 20 | 每篇返回的高赞评论数 |
| `--raw` | false | 原始数据模式 |

## 输出示例（--summary 模式）

```markdown
## 话题: Claude code 人脸验证
数据来源: 5篇笔记, 150条评论 | 最近2天

### 📌 事实层面
- Claude 官方推出身份验证
- 使用 Persona Identities 进行验证

### 💬 主流观点
1. **限制中国用户** (62赞, 5人提及) ⭐强共识
   > "他压根就是不让中国人用" — 用户

### ⚔️ 争议点
- 能否绕过验证？有人称 P 图成功

### 💡 实操信息
- 建议备份工作流和 memory

### 🎯 建议
- 关注官方动态
```

## 限制说明

- 需要小红书登录态（Cookie 认证）
- opencli 浏览器扩展不支持真正并行执行
- 时间精度只到天级别
- 单次调研耗时约 20-30 秒

## 作者

**tec-darren**

## 许可证

本项目采用 GNU General Public License v3.0 许可证 - 详见 [LICENSE](LICENSE) 文件。

## 致谢

- [opencli](https://github.com/jackwener/opencli) - 让这个 skill 成为可能的 CLI 工具
- [Claude Code](https://claude.ai/code) - AI 编程助手平台
