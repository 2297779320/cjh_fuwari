# 程佳豪的技术博客

基于 [Fuwari](https://github.com/saicaca/fuwari)（Astro）的个人技术博客，部署在 GitHub Pages。

- 博客主页：<https://2297779320.github.io/cjh_fuwari/>
- 在线简历：<https://2297779320.github.io/cjh_fuwari/resume/>
- 关于我：<https://2297779320.github.io/cjh_fuwari/about/>
- 系列索引：<https://2297779320.github.io/cjh_fuwari/posts/guide/series/>
- 星标项目：<https://2297779320.github.io/cjh_fuwari/stars/>

## 写什么

Linux 嵌入式与音视频（V4L2 / DRM / ALSA / RK3588 / RT-Thread / 算能 BM Runtime）、AI 应用与端侧模型（Agent、RAG、后训练、量化与部署）、工程实践与面试复盘。

## 本地开发

```sh
pnpm install     # 安装依赖
pnpm dev         # 本地开发 http://localhost:4321
pnpm check       # 类型与 Astro 检查
pnpm format      # Biome 格式化
pnpm build       # 生产构建（astro build → pagefind → friends json）
pnpm new-post <name>
```

## 目录结构

- `src/content/posts/`：文章（Markdown，frontmatter 校验见 `src/content/config.ts`）
- `src/content/spec/`：`about.md`、`resume.md`、`stars.md` 等独立页面内容
- `src/pages/`：路由（首页、文章、归档、简历、关于、星标、系列等）
- `src/config.ts`：站点与导航配置
- `.github/workflows/deploy-pages.yml`：推送到 `main` 自动构建并部署 GitHub Pages

## 许可

博客主题基于 MIT 许可的 [Fuwari](https://github.com/saicaca/fuwari)。文章内容版权归作者所有。
