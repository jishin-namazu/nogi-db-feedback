[中文](README.md) | **日本語**

# 乃木坂アーカイブ · 公開フィードバック

このリポジトリは [**乃木坂アーカイブ（nogi-db.com）**](https://nogi-db.com/ja) の公開不具合報告・フィードバック用トラッカーです。不具合報告、データの誤り、機能のご要望の受付に使用します。

## 投稿ガイドライン

1. **重複確認**：投稿前に [Issue 一覧](https://github.com/jishin-namazu/nogi-db-feedback/issues) を検索し、同じ内容がないかご確認ください。既にある場合は既存の Issue に追記し、重複投稿はお控えください。
2. **1 件につき 1 テーマ**：複数の無関係な不具合や要望を 1 つの Issue にまとめず、テーマごとに分けてご投稿ください。
3. **タイトルと必須項目の記入**：テンプレートの接頭辞（`[Bug]` / `[Data]` / `[Feature]`）は消さず、対象や内容を簡潔にまとめ、該当 URL や再現手順・出典をご記入ください。
4. **プライバシーへの配慮**：本リポジトリの本文および添付画像は**全員に公開されます**。個人情報を含めないようご注意ください。GitHub アカウントをお持ちでない場合や非公開でスクリーンショットを送りたい場合は、[サイト内フィードバック](https://nogi-db.com/ja/feedback) をご利用ください。

## 投稿窓口

| 種別 | 対象内容 | 接頭辞 | フォーム |
| --- | --- | --- | --- |
| 不具合報告 | 表示崩れ、動作不良、エラー、読み込み失敗 | `[Bug]` | [不具合を報告](https://github.com/jishin-namazu/nogi-db-feedback/issues/new?template=04-bug-ja.yml) |
| データ訂正 | メンバー情報、公式写真、楽曲・歌詞、ライブ、ミーグリ情報の誤り・不足 | `[Data]` | [データ訂正を報告](https://github.com/jishin-namazu/nogi-db-feedback/issues/new?template=05-data-ja.yml) |
| 機能要望 | 新機能の追加、絞り込み改善、操作性の向上 | `[Feature]` | [機能要望を送る](https://github.com/jishin-namazu/nogi-db-feedback/issues/new?template=06-feature-ja.yml) |

### タイトルの例

- `[Bug] スマホ版ミーグリ完売表の横スクロール時にヘッダーがずれる`
- `[Data] 36th シングル収録曲の作詞クレジットに誤りがある`
- `[Feature] メンバー詳細ページで同期メンバーを前後に切り替えたい`

## ラベル一覧

| ラベル | 意味 |
| --- | --- |
| `bug` / `data-correction` / `enhancement` | 種別（不具合 / データ訂正 / 機能要望） |
| `lang: zh` / `lang: ja` | 使用言語（中国語 / 日本語） |
| `needs-info` | URL・画像・再現手順などの追加情報が必要 |
| `status: confirmed` | 再現・事実確認済み、対応予定 |
| `status: fixed` | 修正・反映済み |
| `duplicate` / `wontfix` | 重複投稿 / 対応予定なし |
