---
name: "input-otp"
genre: "coding-agent"
url: "https://github.com/guilhermerodz/input-otp"
repo: "guilhermerodz/input-otp"
license: "MIT"
stars: 3398
language: "JavaScript"
created: "2024-02-13"
updated: "2026-09-10"
forks: 102
open_issues: 17
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3698
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2135953856253284813"]
fetched_at: "2026-12-26T00:15:43.795780+00:00"
---

# input-otp

## 出来ること

- ReactでOTP入力欄を組み立てるコンポーネント。実際のテキスト入力は1つに保ち、render propが受け取るslot情報から表示を作る。READMEはSMS autofill、スクリーンリーダー、貼り付け、フォーム連携などを機能として説明している。

## 目的・背景

- 複数の入力欄を連動させる実装で起きる、SMS自動入力やスクリーンリーダー、部分貼り付け、キーボード操作などの問題に対し、単一の実入力を使う設計を提示している。

## 依存関係

- READMEでは依存関係なしと記載。React 16.8から19に対応すると説明されている。

## 実行条件

- Reactアプリで利用する。READMEの例ではnpmで`input-otp`をインストールし、`OTPInput`を読み込む。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install input-otp`で導入し、`OTPInput`に`maxLength`と`render`を指定する。`render`へ渡されるslotsを使って各スロットの表示を作る。

## 変更履歴

- 2026-12-26: 初回登録
