# GitHub Trending 趋势日报

本仓库用于存放 [@morehao/dsh-github-trending](https://github.com/morehao/dsh-github-trending) 插件按日 / 周 / 月生成的 GitHub 趋势榜中文日报。

## 内容来源

- 抓取、中文简介、周期总结与渲染由本地 `trendradar` 核心完成，插件只负责调度与配置。
- 每次运行在 `trending/` 下写入当期日报，先提交到 `trending/<日期>` 分支并推送，再开 PR 合并回 `main`。
- 调度时间：每天 08:30（Asia/Shanghai），一次产出日 / 周 / 月三份榜单。

## 目录约定

| 路径 | 说明 |
| --- | --- |
| `trending/` | 核心输出的趋势日报，按日期归档 |
| `README.md` | 本说明 |
| `.gitignore` | 排除系统与编辑器临时文件、依赖目录、密钥 |

## 说明

- 内容由核心与模型自动生成，不要手工改日报正文；需要调整格式请改插件或核心配置后重跑。
- 本仓库不做开发，仅作日报归档与历史留痕。