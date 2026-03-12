---
name: xiaohongshu-skills
description: 小红书（Xiaohongshu/RED）自动化技能 - 支持自动发布、自动评论、自动检索。基于 Chrome DevTools Protocol (CDP) 实现浏览器自动化，支持多账号管理、无头模式、内容数据抓取等功能。
metadata:
  version: "1.0.0"
  platform: xiaohongshu
  language: zh-CN
---

# 小红书自动化技能 (XiaohongshuSkills)

支持小红书自动发布、自动评论、自动检索的 Skill。通过 Chrome DevTools Protocol (CDP) 实现自动化发布，支持多账号管理、无头模式运行、自动搜索素材与内容数据抓取等功能。

## ✨ 功能特性

- **📝 自动化发布**：自动填写标题、正文、上传图片
- **🏷️ 话题标签自动写入**：识别正文最后一行 `#标签`，自动提取并写入
- **👤 多账号支持**：支持管理多个小红书账号，各账号 Cookie 隔离
- **👻 无头模式**：支持后台运行，无需显示浏览器窗口
- **🔌 远程 CDP 支持**：可通过 `--host` / `--port` 连接远程 Chrome 调试端口
- **🖼️ 图片下载**：支持从 URL 自动下载图片，自动添加 Referer 绕过防盗链
- **🔐 登录检测**：自动检测登录状态，未登录时自动切换到有窗口模式扫码
- **💾 登录状态缓存**：`check_login` 默认本地缓存 12 小时，减少重复跳转校验
- **🔍 内容检索与详情读取**：支持搜索笔记并获取指定笔记详情（含评论数据）
- **💬 笔记评论**：支持按 `feed_id + xsec_token` 对指定笔记发表一级评论
- **📢 通知评论抓取**：支持在 `/notification` 页面抓取 `you/mentions` 接口返回
- **📊 内容数据看板抓取**：支持抓取"笔记基础信息"表（曝光/观看/点赞等）并导出 CSV

## 📋 环境要求

- Python 3.10+
- Google Chrome 浏览器
- Windows 操作系统（目前仅测试 Windows）

## 🚀 快速开始

### 1. 首次登录

```bash
python scripts/cdp_publish.py login
```

在弹出的 Chrome 窗口中扫码登录小红书。

### 2. 启动/测试浏览器（不发布）

```bash
# 启动测试浏览器（有窗口，推荐）
python scripts/chrome_launcher.py

# 无头启动测试浏览器
python scripts/chrome_launcher.py --headless

# 检查当前登录状态
python scripts/cdp_publish.py check-login

# 重启测试浏览器
python scripts/chrome_launcher.py --restart

# 关闭测试浏览器
python scripts/chrome_launcher.py --kill
```

### 3. 发布内容

```bash
# 无头模式（推荐，默认自动发布）
python scripts/publish_pipeline.py --headless \
    --title "文章标题" \
    --content "文章正文" \
    --image-urls "https://example.com/image.jpg"

# 有窗口预览模式（仅填充，不自动点发布）
python scripts/publish_pipeline.py \
    --preview \
    --title "文章标题" \
    --content "文章正文" \
    --image-urls "https://example.com/image.jpg"

# 从文件读取内容
python scripts/publish_pipeline.py --headless \
    --title-file title.txt \
    --content-file content.txt \
    --image-urls "https://example.com/image.jpg"

# 正文最后一行可放话题标签（最多 10 个）
# 例如 content.txt 最后一行：
# #春招 #26届 #校招 #求职 #找工作

# 使用本地图片
python scripts/publish_pipeline.py --headless \
    --title "文章标题" \
    --content "文章正文" \
    --images "C:\path\to\image.jpg"
```

### 4. 多账号管理

```bash
# 列出所有账号
python scripts/cdp_publish.py list-accounts

# 添加新账号
python scripts/cdp_publish.py add-account myaccount --alias "我的账号"

# 登录指定账号
python scripts/cdp_publish.py --account myaccount login

# 使用指定账号发布
python scripts/publish_pipeline.py --account myaccount --headless \
    --title "标题" --content "正文" --image-urls "URL"

# 设置默认账号
python scripts/cdp_publish.py set-default-account myaccount

# 切换账号（清除当前登录，重新扫码）
python scripts/cdp_publish.py switch-account
```

### 5. 搜索内容、查看笔记详情与评论通知抓取

```bash
# 搜索笔记（可选筛选）
python scripts/cdp_publish.py search-feeds --keyword "春招"
python scripts/cdp_publish.py search-feeds --keyword "春招" --sort-by 最新 --note-type 图文

# 获取笔记详情（feed_id 与 xsec_token 可从搜索结果中获取）
python scripts/cdp_publish.py get-feed-detail \
    --feed-id 67abc1234def567890123456 \
    --xsec-token YOUR_XSEC_TOKEN

# 给笔记发表评论（一级评论）
python scripts/cdp_publish.py post-comment-to-feed \
    --feed-id 67abc1234def567890123456 \
    --xsec-token YOUR_XSEC_TOKEN \
    --content "写得很实用，感谢分享！"

# 抓取"评论和@"通知接口（you/mentions）
python scripts/cdp_publish.py get-notification-mentions
```

### 6. 获取内容数据表（content_data）

```bash
# 抓取"笔记基础信息"数据表
python scripts/cdp_publish.py content-data

# 导出 CSV
python scripts/cdp_publish.py content-data --csv-file "/abs/path/content_data.csv"
```

## 📖 命令参考

### 话题标签（publish_pipeline.py）

- 从正文中提取规则：若"最后一个非空行"全部由 `#标签` 组成，则提取为话题标签并从正文移除
- 标签输入策略：逐个输入 `#标签`，等待 `3` 秒，再发送 `Enter` 进行确认
- 建议数量：`1-10` 个标签；超过平台限制时请手动精简
- 示例（正文最后一行）：`#春招 #26届 #校招 #春招规划 #面试`

### publish_pipeline.py 选项

```
--headless              无头模式运行
--preview               预览模式（不自动发布）
--title                 文章标题
--content               文章正文
--title-file            从文件读取标题
--content-file          从文件读取正文
--image-urls            图片 URL（逗号分隔）
--images                本地图片路径（逗号分隔）
--account               指定账号
--host                  远程 CDP 主机
--port                  远程 CDP 端口
--skip-file-check       跳过本地文件预校验
```

## 🔧 在 OpenClaw 中使用

### 安装

```bash
npx skills add https://github.com/white0dew/XiaohongshuSkills
```

### 使用示例

在 OpenClaw 对话中：

> "帮我发布一篇小红书笔记，标题是'春招经验分享'，内容是面试心得，配图是 https://example.com/image.jpg"

Agent 会自动：
1. 调用 `publish_pipeline.py`
2. 填充标题、正文、图片
3. 提取话题标签
4. 自动发布

## 📁 项目结构

```
XiaohongshuSkills/
├── scripts/
│   ├── cdp_publish.py      # CDP 发布核心
│   ├── publish_pipeline.py # 发布流水线
│   └── chrome_launcher.py  # Chrome 启动器
├── public/
│   └── images/             # 示例图片
├── requirements.txt        # Python 依赖
└── README.md              # 项目文档
```

## ⚠️ 注意事项

1. **登录状态**：首次使用需要扫码登录，登录状态会缓存 12 小时
2. **图片格式**：支持 JPG、PNG 格式，建议使用高清图片
3. **话题标签**：最多 10 个，放在正文最后一行
4. **频率限制**：避免过于频繁的发布操作
5. **平台规则**：遵守小红书社区规范，避免违规内容

## 🔗 相关链接

- GitHub: https://github.com/white0dew/XiaohongshuSkills
- 支持平台: OpenClaw、Codex、Claude Code 等

---

*小红书自动化技能 v1.0.0*
