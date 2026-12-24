# Antigravity Themes

自用 Google Antigravity 桌面端主题合集插件。整个仓库本身就是一个 Antigravity 主题插件，克隆一次即可使用仓库里的全部主题（单个插件最多支持 32 套主题）。

## 已收录主题（共 2 套）

1. **`排球少年 · 乌野原画（网上高清）`**（Dark，`themes/haikyuu-karasuno.json`）
   - 首页壁纸：`assets/hinata-karasuno/home-4k-karasuno.png`（3840×2160 乌野 10 人线稿群像）
   - 聊天壁纸：`assets/hinata-karasuno/chat-web-attack.png`（1920×1080 乌野冲网原画）
2. **`化物语 ED · 君の知らない物語`**（Dark，`themes/kimi-no-shiranai-dark.json`）
   - 首页壁纸：`assets/bakemonogatari-ed/ed-home.jpg`（夏日大三角星空 ED 风格）
   - 聊天壁纸：`assets/bakemonogatari-ed/ed-chat-starry.jpg` + 动态星轨边栏 `assets/bakemonogatari-ed/ed-column.svg`

## 安装方法

将本仓库克隆到 Antigravity 全局插件目录即可：

```bash
# Windows (PowerShell)
git clone https://github.com/6688225/antigravity-themes.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-themes"

# macOS / Linux
git clone https://github.com/6688225/antigravity-themes.git ~/.gemini/config/plugins/antigravity-themes
```

随后在 Antigravity 中进入 **Settings > Appearance > Preset**（或插件页 **Themes**）点击 **Apply** 即可切换。

## 添加新主题

1. 在 `assets/<新主题名>/` 下放入对应壁纸（`.png` / `.jpg` / `.webp` ≤ 4 MiB，或 `.svg` ≤ 512 KiB）。
2. 在 `themes/<新主题名>.json` 新增一套主题配置。
3. 提交并推送即可同步到所有设备。

## 素材说明

部分壁纸素材来源于网络公开壁纸站或定制生成，仅用于个人学习与本地美化展示。
