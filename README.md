# youtube-transcript

YouTube 视频文字稿/字幕下载工具（WorkBuddy / CodeBuddy Skill）。

## 功能

- 通过 URL 或视频 ID 下载 YouTube 字幕（支持手动上传与自动生成两种）
- 多语言优先级、翻译、章节切分、说话人识别
- 首次抓取后缓存元数据与原始字幕，重新格式化无需再请求网络
- 直连 InnerTube API 被风控拦截时自动回退 yt-dlp
- **v1.2.0 新增**：yt-dlp 直连模式（`--remote-components ejs:github` 绕过 n-challenge JS 风控）、滚动字幕去重算法、macOS cookies 浏览器选择建议（Chrome 优先）

## 安装

复制到 skills 目录：

```bash
cp -R . ~/.workbuddy/skills/youtube-transcript/
```

依赖：`bun`（或 `npx -y bun`）、可选 `yt-dlp`（回退用，建议保持最新版本）。

## 用法

```bash
# 默认：英文 markdown 文字稿（带时间戳）
bun scripts/main.ts 'https://www.youtube.com/watch?v=VIDEO_ID'

# 指定语言优先级
bun scripts/main.ts 'https://www.youtube.com/watch?v=VIDEO_ID' --languages zh,en

# 字幕被风控拦截时，脚本自动回退 yt-dlp；仍失败则用直连模式：
pip3 install --upgrade yt-dlp
yt-dlp --cookies-from-browser chrome \
  --remote-components ejs:github \
  --skip-download --write-auto-subs \
  --sub-langs "en.*,zh.*" --sub-format "vtt" \
  -o "yt-subs-%(id)s" 'https://www.youtube.com/watch?v=VIDEO_ID'
```

完整选项（SRT 输出、章节、说话人识别、翻译、缓存刷新等）见 [SKILL.md](./SKILL.md)。

## 目录结构

```
├── SKILL.md              # Skill 定义与完整使用文档
├── scripts/              # TypeScript 实现（bun 运行时）
│   ├── main.ts           # CLI 入口
│   ├── youtube.ts        # InnerTube API + yt-dlp 回退
│   ├── transcript.ts     # 字幕解析与句子切分
│   └── ...
└── prompts/
    └── speaker-transcript.md  # 说话人识别提示词模板
```

## 来源

基于 [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills#baoyu-youtube-transcript) 的 baoyu-youtube-transcript v1.1.0，补充了 2026-08 YouTube 风控环境下的实战经验。
