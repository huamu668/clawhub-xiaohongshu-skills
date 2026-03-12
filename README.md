# 小红书自动化技能 (XiaohongshuSkills)

支持小红书自动发布、自动评论、自动检索的 Skill。

## 功能

- 📝 自动化发布 - 自动填写标题、正文、上传图片
- 🏷️ 话题标签自动写入
- 👤 多账号支持
- 👻 无头模式
- 🔍 内容检索与详情读取
- 💬 笔记评论
- 📊 内容数据看板抓取

## 安装

```bash
npx skills add https://github.com/white0dew/XiaohongshuSkills
```

## 使用

```bash
# 登录
python scripts/cdp_publish.py login

# 发布内容
python scripts/publish_pipeline.py --headless \
  --title "文章标题" \
  --content "文章正文 #标签1 #标签2" \
  --image-urls "https://example.com/image.jpg"

# 搜索笔记
python scripts/cdp_publish.py search-feeds --keyword "关键词"
```

## 文档

详细文档见 [skill.md](skill.md)

## 来源

https://github.com/white0dew/XiaohongshuSkills
