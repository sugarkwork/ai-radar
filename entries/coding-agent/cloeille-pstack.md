---
name: "pstack - Hermes Plugin"
genre: "coding-agent"
url: "https://github.com/Cloeille/pstack"
repo: "Cloeille/pstack"
stars: 37
forks: 13
open_issues: 1
size_kb: 3430
language: "TypeScript"
created: "2026-09-17"
updated: "2026-12-16"
archived: false
license: "MIT"
commits_30d: 14
commits_90d: 45
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2122902662765060205"]
fetched_at: "2026-12-23T13:11:59.249265+00:00"
---

# pstack - Hermes Plugin

## 出来ること

- poteto-modeが調査、バグ修正、機能追加、性能改善、リファクタリングなどの手順を選択する。コード探索、設計、並列作業、レビュー、検証向けスキルも提供する。

## 目的・背景

- 作者はCursor向けのpotetoのpstackをHermes Agent向けに移植したと説明している。Hermesのdelegate_taskとスキル読み込みを利用する。

## 依存関係

- Hermes Agent。委譲モデルはsetup-pstackで設定できる。役割別モデルの経路指定にはadvanced-delegationプラグインを利用する構成が記載されている。

## 実行条件

- Hermesプロファイルのplugins/pstackに配置し、skills.external_dirsにスキルディレクトリを登録する。READMEによると次のセッション開始時に読み込まれる。OS別の対応条件はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、pstackをHermesプロファイルのplugins/pstackにコピーまたはシンボリックリンクする。

```bash
ln -s /path/to/pstack ~/.hermes/profiles/<profile>/plugins/pstack
hermes config set skills.external_dirs '["plugins/pstack/skills"]'
```

次のHermesセッションで `/poteto-mode` を使う。コード探索には `/how how does auth work in this repo` の例がある。

## 変更履歴

- 2026-12-23: 初回登録
