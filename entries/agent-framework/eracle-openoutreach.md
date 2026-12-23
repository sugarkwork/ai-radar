---
name: "OpenOutreach"
genre: "agent-framework"
url: "https://github.com/eracle/OpenOutreach"
repo: "eracle/OpenOutreach"
license: "Apache-2.0"
stars: 4112
language: "Python"
created: "2016-10-07"
updated: "2026-12-21"
forks: 726
open_issues: 1
commits_30d: 38
commit_cadence: "daily"
commits_90d: 92
size_kb: 15892
archived: false
flags: ["unverified"]
risk_notes: "READMEの取得内容が「What You Need」の途中で終わっているため、必要なAPIキーや料金・利用条件の全容は確認できていない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2134063912513425629"]
fetched_at: "2026-12-23T03:17:37.528178+00:00"
---

# OpenOutreach

## 出来ること

- 公式READMEは、製品と対象市場の説明から見込み客を探索し、ICPに照らした適格性と選定理由を示し、メールを作成・送信するセルフホスト型CLIと説明している。READMEによれば、`find`は適格リードをCSVで出力し、`send`は保存済みリードへメールを送り、`status`は設定・ブロック状況・件数を表示する。これらはREADME上の機能説明で、実用性や成果は独立検証していない。

## 目的・背景

- READMEは、リード一覧を持ち込まず製品と対象市場の説明を入力する設計とし、各リードについて選定理由を文章で示すことを特徴としている。

## 依存関係

- READMEは、LLM APIキーとメール探索APIキーが必要と説明し、OpenAI、Anthropic、OpenAI互換エンドポイントおよびBetterContactを例示している。READMEの取得内容が必要なものの説明途中で終わっているため、依存関係の全容は未確認。

## 実行条件

- READMEにはセルフホスト型CLIとしての利用が記載されている。OSや追加の実行環境条件は取得したREADME範囲から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は以下。
```bash
uv tool install openoutreach
openoutreach
```
目的や件数を指定する例として `openoutreach run 5`、オンボーディングのみを行う例として `openoutreach init` も記載されている。

## 変更履歴

- 2026-12-23: 初回登録
