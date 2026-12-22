---
name: "pi-charter"
genre: "coding-agent"
url: "https://github.com/win4r/pi-charter"
repo: "win4r/pi-charter"
license: "MIT"
stars: 14
language: "TypeScript"
created: "2026-11-13"
updated: "2026-11-26"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 5
size_kb: 192
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2122223179514961943"]
fetched_at: "2026-12-21T17:10:49.541375+00:00"
---

# pi-charter

## 出来ること

- Pi coding agent向けに、変更ごとの短い契約（charter）を作成・承認し、実装、プロジェクトのチェック、独立監査、任意の整理を順に進めるワークフローを提供します。READMEの説明では、承認後に契約を変更できないようにし、受け入れ基準ごとの証拠を要求し、チェック結果や判断記録からレポートを生成します。これらはREADMEに記載された機能説明で、独立した実機検証はしていません。

## 目的・背景

- READMEでは、モデル自身の要約に頼らず保存された事実からレポートを作ること、実装と監査を分離して受け入れ基準を確認することを設計目的として説明しています。モデルの往復回数やトークンを抑える設計上の工夫も記載されています。

## 依存関係

- README記載の要件はPi 1.5以降とNode.js 22.19以降です。Gitは任意ですが推奨されています。npmには未公開と記載されており、公開後にnpm経由で導入できる予定と説明されています。

## 実行条件

- Pi上でプロジェクトディレクトリから`/charter`を実行します。追加設定は`/charter setup`から行えます。設定ファイルはプロジェクト内の`.pi/charter.json`、または全プロジェクト向けの`~/.pi/agent/charter.json`としてREADMEに案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：

```bash
git clone <this repository> pi-charter
pi install ./pi-charter
```

その後、Piのプロジェクトディレクトリで次を実行します。

```text
/charter
```

これにより、READMEの説明では現在のセッションモデルを使う実装担当と監査担当を含む既定設定でCharterモードが開始します。

## 変更履歴

- 2026-12-22: 初回登録
