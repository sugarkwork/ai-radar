---
name: "jev-review"
genre: "coding-agent"
url: "https://github.com/cntryl/jev-review"
repo: "cntryl/jev-review"
license: "MIT"
stars: 0
language: "TypeScript"
created: "2026-12-01"
updated: "2026-12-30"
forks: 1
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 8
size_kb: 222
archived: false
flags: ["unverified"]
risk_notes: "READMEではリポジトリをローカル評価用のprivateリポジトリとし、npm公開用に設定していないと説明している。一般利用者が取得できるかは確認できていない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2129931623193805293"]
fetched_at: "2027-01-02T11:42:25.853026+00:00"
---

# jev-review

## 出来ること

- コード差分、バグ探索、最適化、凍結した実装への反例検討、issue、文書、優先順位、backlog、候補検証の各レビューをCLIから実行する。Jevの所見は検証の手掛かりであり、欠陥や優先度の確証ではない。

## 目的・背景

- 型付きのJevレビューをローカルCLIで行い、レビュー対象やモードごとの証拠要件を定める。READMEは、個別issue/PRレビューが保存済みJSONまたはテキストを使うローカル評価であること、Jevが返すのは型付き確率とカテゴリでパッチ向け説明ではないことを記載している。

## 依存関係

- README記載のセットアップは npm install、npm run ci、npm link。TypeSafeの利用には TYPESAFE_API_KEY または ~/.config/typesafe/jev.key に保存したキーが必要。キーはリクエストやレシートにコピーしないと説明されている。

## 実行条件

- Node.js 22.18以上。フォーマット、lint、型チェック、単体テスト、ベンチマーク、packコマンドにはVite+を使用。コードレビューではGitのbase/head差分や契約文書を指定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install` で依存関係を導入する。2. `npm run ci` を実行する。3. `npm link` でCLIをリンクする。4. `jev-review describe` でモード要件と使用例を確認する。コード差分のレビュー例は `jev-review code /path/to/repo --base origin/main --head HEAD --contract docs/product-contract.md`。

## 変更履歴

- 2027-01-02: 初回登録
