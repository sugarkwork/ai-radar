---
name: "pi-openai-compat"
genre: "coding-agent"
url: "https://github.com/BillJr99/pi-openai-compat"
repo: "BillJr99/pi-openai-compat"
license: "unknown"
stars: 9
language: "TypeScript"
created: "2026-05-12"
updated: "2026-12-21"
forks: 10
open_issues: 2
commits_30d: 54
commit_cadence: "daily"
commits_90d: 83
size_kb: 690
archived: false
flags: ["unverified"]
risk_notes: "プロバイダー一覧はコミュニティ提供の便宜的なテンプレートで、READMEも推奨やデータ取扱いを保証していないと記載。各プロバイダーの料金、無料枠、上限、カード要否、利用条件はこのREADMEだけでは確定できない。ライセンスは取得済み情報でunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134182018527232490"]
fetched_at: "2026-12-22T12:26:19.903635+00:00"
---

# pi-openai-compat

## 出来ること

- piにOpenAI互換のLLMエンドポイントをプロバイダーとして登録し、そのモデルをpi標準の`/model`一覧と`Ctrl+L`の切替画面に表示する拡張。複数プロバイダーを同時登録できる。READMEにはOpenRouter、NVIDIA NIM、Nous Research Portalなどのテンプレートが掲載されている。

## 目的・背景

- OpenAI互換エンドポイントのモデルを、独自のモデル選択UIを作らずpi標準の選択機能から使えるようにする。READMEはプロバイダー一覧について、コミュニティ提供の便宜的な一覧であり、推奨ではないと説明している。

## 依存関係

- pi-coding-agentの拡張として配布される。README記載の導入方法はnpmまたはGitHubからの`pi install`。その他の依存関係はREADME抜粋から確認できない。

## 実行条件

- pi上で拡張を導入し、利用するプロバイダーの認証情報を入力する。プロバイダーによってAPIキー等が必要で、認証情報やプロンプトを送信する先の条件は各プロバイダーごとに確認が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:@billjr99/pi-openai-compat`、または`pi install git:github.com/BillJr99/pi-openai-compat`を実行。2. pi内で`/compat-login`を実行し、プロバイダーを選んで認証情報を入力。3. モデル一覧に反映されたら`/model`から選択。インストール時にpiが起動中なら、先に`/reload`を実行する。

## 変更履歴

- 2026-12-22: 初回登録
