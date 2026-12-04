---
name: "AI 娘设定图集"
genre: "link-asset"
url: "https://github.com/lmy414/ai-chan-sheets"
repo: "lmy414/ai-chan-sheets"
license: "unknown"
stars: 985
language: "Python"
created: "2026-10-08"
updated: "2026-12-02"
forks: 77
open_issues: 1
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 33
size_kb: 1283143
archived: false
flags: ["unverified"]
risk_notes: "READMEは補完部分にCC BY-NC-SA 4.0を掲げていますが、GitHub API上のlicenseはunknownです。READMEによれば、原始立绘とキャラクターの権利は原作者に帰属します。各素材へのライセンス適用範囲はREADMEの説明を確認してください。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ByuMo05/status/2128128139746480488"]
fetched_at: "2026-12-03T03:38:10.917680+00:00"
---

# AI 娘设定图集

## 出来ること

- AIキャラクターの立ち絵をもとに、三視図・表情・服装・道具をまとめた横版設定板を収録しています。READMEによると、19件のキャラクター項目と20セットの主設定板があり、各設定板は22点の素材で構成されています。プレビュー、分区画像、原ピクセル切片、制作記録も含みます。

## 目的・背景

- 立ち絵を整理し、見えない側面や表情などを推定補完して、統一形式の設定板にまとめるプロジェクトです。READMEは、補完箇所が推定であることを説明しています。

## 依存関係

- README記載の母版再構成・検証・閲覧用画像生成・原ピクセル切片作成スクリプトにはPillowが必要です。

## 実行条件

- READMEの手順では、Python環境にPillowをインストールしてスクリプトを実行します。READMEは第13～19項目と第09項目の修正分について、独立素材から母版を再構成できるとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install Pillow` の後、例として `python scripts/compose_landscape.py "设定图/13_GPT娘_Q版白紫龙娘"` で母版を再構成し、`python scripts/verify_board.py "设定图/13_GPT娘_Q版白紫龙娘"` で検証します。

## 変更履歴

- 2026-12-04: 初回登録
