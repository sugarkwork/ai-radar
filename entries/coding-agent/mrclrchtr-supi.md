---
name: "SuPi — Extension Stack for the Pi Coding Agent"
genre: "coding-agent"
url: "https://github.com/mrclrchtr/supi"
flags: ["unverified"]
risk_notes: "Language server、Context7、Web検索など一部機能は外部サーバーやAPIキー等の設定に依存する。拡張機能はユーザー権限で動作するため、READMEはインストール前にパッケージを確認するよう案内している。"
repo: "mrclrchtr/supi"
stars: 111
forks: 12
open_issues: 51
size_kb: 55557
language: "TypeScript"
created: "2026-04-13"
updated: "2026-12-26"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124397500186374306"]
fetched_at: "2026-12-26T22:41:33.656037+00:00"
---

# SuPi — Extension Stack for the Pi Coding Agent

## 出来ること

- Pi coding agent向けの拡張スタック。READMEでは、Language ServerやTree-sitterを使ったコードの定義・参照・診断・リファクタリング、WebページとContext7のライブラリ文書参照、質問フォーム、設定画面やコンテキスト使用量の表示などを紹介している。機能の一部は外部サービスやLanguage Serverの設定が必要。

## 目的・背景

- READMEによると、エージェントがコードをシンボル単位で扱い、必要なときに利用者へ質問し、モデルに渡す情報や費用を利用者が調整できるようにするPi向け拡張スタック。

## 依存関係

- PiとNode.js 22.19以降が必要で、`pi` コマンドがPATH上にあること。コードインテリジェンスの一部には利用言語向けLanguage ServerがPATH上に必要。Context7文書取得には`CONTEXT7_API_KEY`、Web検索にはBraveまたはExaの設定が必要とREADMEに記載されている。

## 実行条件

- Piをプロジェクト内で起動し、`/trust`でプロジェクト承認を保存してから、ターミナルで`npx @mrclrchtr/supi-installer@latest`を実行する手順。Recommendedスタックを選んで変更を確認・承認し、Piで`/reload`または再起動する。個別パッケージは`pi install npm:@mrclrchtr/supi-code-intelligence`の形式で導入できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. PiとNode.js 22.19以降を用意し、`pi`をPATHに通す。
2. プロジェクト内でPiを起動して`/trust`を実行。
3. `npx @mrclrchtr/supi-installer@latest`を実行し、Recommendedスタックを選択、変更を確認して承認。
4. Piで`/reload`を実行するか再起動。必要な機能に応じてLanguage ServerやAPIキーを設定する。

## 変更履歴

- 2026-12-26: 初回登録
