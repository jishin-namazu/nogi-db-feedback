**中文** | [日本語](README.ja.md)

# 乃木坂档案馆 · 公开意见反馈

本仓库为 [**乃木坂档案馆（nogi-db.com）**](https://nogi-db.com/zh) 的公开问题追踪与反馈仓库，仅用于收集页面问题、资料勘误与功能建议。

## 提交规范

1. **先检索再提交**：提交前请先在 [Issues 列表](https://github.com/jishin-namazu/nogi-db-feedback/issues) 中搜索关键词。若已有相同反馈，请在原 Issue 下补充信息，避免重复提交。
2. **一题一单**：每条 Issue 仅描述一个独立问题或一项建议，请勿在单条 Issue 中混杂多个无关主题。
3. **规范填写标题与必填项**：保留模板预设的标题前缀（`[Bug]` / `[Data]` / `[Feature]`），用简明的话概括对象或现象，并按模板填写页面链接、复现步骤或核对依据。
4. **注意隐私边界**：本仓库中的文字与图片均为**公开可见**，请勿包含任何个人隐私信息。没有 GitHub 账号或需要发送仅站长可见的私密截图时，请使用 [站内反馈页](https://nogi-db.com/zh/feedback)。

## 提交入口

| 类型 | 适用范围 | 标题前缀 | 入口 |
| --- | --- | --- | --- |
| 页面问题 | 排版错位、交互异常、报错、加载失败 | `[Bug]` | [提交页面问题](https://github.com/jishin-namazu/nogi-db-feedback/issues/new?template=01-bug-zh.yml) |
| 资料勘误 | 成员档案、公式照、曲目歌词、公演歌单、握手会数据有误或遗漏 | `[Data]` | [提交资料勘误](https://github.com/jishin-namazu/nogi-db-feedback/issues/new?template=02-data-zh.yml) |
| 功能建议 | 新增功能、筛选优化、交互改进 | `[Feature]` | [提交功能建议](https://github.com/jishin-namazu/nogi-db-feedback/issues/new?template=03-feature-zh.yml) |

### 标题示例

- `[Bug] 移动端握手会完售表横向滚动时表头错位`
- `[Data] 36 单收录曲作词信息有误`
- `[Feature] 成员详情页支持快速切换同期的上一位/下一位成员`

## 标签说明

| 标签 | 说明 |
| --- | --- |
| `bug` / `data-correction` / `enhancement` | 问题分类（页面问题 / 资料勘误 / 功能建议） |
| `lang: zh` / `lang: ja` | 反馈语言（中文 / 日语） |
| `needs-info` | 信息不足，需要补充页面链接、截图或复现步骤 |
| `status: confirmed` | 已复现或核实无误，排期处理中 |
| `status: fixed` | 已修复并上线 |
| `duplicate` / `wontfix` | 重复反馈 / 暂不计划实施 |
