---
name: "landmines"
genre: "coding-agent"
url: "https://github.com/interfere-inc/landmines"
repo: "interfere-inc/landmines"
license: "MIT"
stars: 899
language: "TypeScript"
created: "2026-10-28"
updated: "2026-12-21"
forks: 29
open_issues: 20
commits_30d: 39
commit_cadence: "daily"
commits_90d: 67
size_kb: 650
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Ryrenz/status/2123220564550484220"]
fetched_at: "2026-12-24T10:54:16.188466+00:00"
---

# landmines

## 出来ること

- Oxlint用ルールを追加し、テストダブルによる依存挙動の置換、固定待機、テスト再試行、MSWの未処理リクエストを許容する設定などを検出する。READMEでは、各ルールのエラーに修正方針を示すとしている。

## 目的・背景

- READMEは、CIを通すために失敗を隠したり不安定さを再試行で覆ったりするコードを検出し、同じlint修正ループ内で対処できるようにする目的を説明している。READMEによるとInterfereの本番環境で開発・利用されている。

## 依存関係

- README記載の導入コマンドは `bun add -d oxlint @interfere/landmines`。Oxlint 1.81以降、Node.js 22.18以降が必要。

## 実行条件

- OxlintとNode.jsが必要。READMEでは最低バージョンをそれぞれOxlint 1.81、Node.js 22.18としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `bun add -d oxlint @interfere/landmines` で導入し、`.oxlintrc.json` に `"extends": ["./node_modules/@interfere/landmines/configs/recommended.json"]` を設定する。READMEには `recommended`（correctnessとsuspicious）に加え、カテゴリ別設定や個別ルールを登録する例もある。

## 変更履歴

- 2026-12-24: 初回登録
