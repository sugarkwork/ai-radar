---
name: "@charmland/pi-hyper-provider"
genre: "coding-agent"
url: "https://github.com/charmbracelet/pi-hyper-provider"
repo: "charmbracelet/pi-hyper-provider"
license: "MIT"
stars: 30
language: "TypeScript"
created: "2026-06-13"
updated: "2026-12-16"
forks: 6
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 24
size_kb: 387
archived: false
flags: ["unverified"]
risk_notes: "Hyperの料金、利用上限、APIキー取得条件、対応モデルの一覧、および実際の推論動作は、このREADMEだけでは確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2131645360736977000"]
fetched_at: "2026-12-27T13:21:57.625410+00:00"
---

# @charmland/pi-hyper-provider

## 出来ること

- PiにCharmのHyper推論プロバイダーを登録する拡張。OAuthまたはAPIキーで認証し、利用可能なモデルを検出してPiのモデル一覧から選べる。Hypercredit残高とチーム名をステータス行に表示する設定もある。

## 目的・背景

- PiからCharm Hyperを利用するためのプロバイダー拡張。READMEによると、認証情報の設定後にモデル一覧を取得し、成功した最新の一覧をPiの標準モデルストアに保存する。

## 依存関係

- Piが必要。READMEにはPiの拡張として導入する手順があるが、必要なPiのバージョンや追加依存パッケージは記載されていない。

## 実行条件

- OAuthを使う場合はPiで`/login`を開き、`Subscription`から`Charm Hyper`を選ぶ。APIキーを使う場合は`HYPER_API_KEY`環境変数を設定してPiを起動する。モデル一覧を更新するにはTUIを開く。TUIとRPCモードでは一覧が更新され、その他の非対話モードでは保存済みの一覧が使われる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pi install npm:@charmland/pi-hyper-provider`で導入し、OAuthまたは`HYPER_API_KEY`で認証する。Piで`/model`を開き、プロバイダー名`hyper`またはモデル名（例：`glm-5.1`）で検索して選択する。ステータス表示は`/hyper-status`から設定できる。

## 変更履歴

- 2026-12-27: 初回登録
