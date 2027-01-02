---
name: "pi-free-providers"
genre: "coding-agent"
url: "https://github.com/apmantza/pi-free"
repo: "apmantza/pi-free"
license: "MIT"
stars: 207
language: "TypeScript"
created: "2026-03-18"
updated: "2027-01-01"
forks: 33
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 6849
archived: false
flags: ["unverified"]
risk_notes: "プロバイダーごとの料金、無料枠の上限や継続条件、必要なアカウント・APIキーの詳細はこのREADMEだけでは一律に確定できない。利用前に各プロバイダーの条件を確認すること。記載された機能と手順はREADMEに基づくもので、独立した実機検証は未実施。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2138893061803364619"]
fetched_at: "2027-01-02T07:37:26.610457+00:00"
---

# pi-free-providers

## 出来ること

- Pi拡張として追加プロバイダーを登録し、無料モデルのみの表示やプロバイダー別のモデル切り替えを提供する。READMEではKilo、Cline、FastRouter、Ollama Cloudなどを挙げ、OpenRouterには無料モデルだけを表示する切り替えを追加すると説明している。認証はプロバイダーが提供するOAuthまたはAPIキーに対応。

## 目的・背景

- 複数のモデルプロバイダーをPiから利用できるようにし、無料モデルを絞り込んで選べるようにする拡張。READMEは無料・有料の両方のプロバイダーを扱うと説明している。

## 依存関係

- Pi拡張として利用する。READMEによると、`opencode-free`モデルの利用にはBunが必要で、PATHまたは既定のインストール先から検出される。別の場所にある場合は`PI_FREE_OPENCODE_BUN`で実行ファイルのパスを指定できる。他のプロバイダーにはBunは不要と記載されている。

## 実行条件

- README記載のインストール方法は、公開npmパッケージを使う`pi install npm:pi-free`、またはGitHub版を使う`pi install git:github.com/apmantza/pi-free`。モデルを`/model`に表示するには、各プロバイダーへのログインまたはAPIキーが必要。ClineとKiloは`/login cline`、`/login kilo`によるOAuthログインに対応すると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Piで`pi install npm:pi-free`を実行する。 2. 利用するプロバイダーにログインするか、READMEが案内するプロバイダー別設定に従ってAPIキーを設定する。 3. `Ctrl+L`でモデル選択を開き、無料モデルを選ぶ。無料モデルのみの表示は既定で有効とREADMEに記載されている。プロバイダー別表示は`/toggle-kilo`など、OpenRouterの無料モデル表示は`/toggle-openrouter`で切り替える。

## 変更履歴

- 2027-01-02: 初回登録
