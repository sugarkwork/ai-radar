---
name: "Octomind"
genre: "coding-agent"
url: "https://github.com/Muvon/octomind"
repo: "Muvon/octomind"
license: "Apache-2.0"
stars: 679
language: "Rust"
created: "2025-06-01"
updated: "2026-12-25"
forks: 105
open_issues: 9
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 25516
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はRust製、CI pipe・daemon・WebSocket・ACP実行、承認ポップアップなしと主張するが、提供されたREADME抜粋ではこれらの実行形態や言語を確認できない。READMEはターミナル向けエージェントと説明し、guardrailsファイルがない既定状態では役割が許す全ツールを使えるとしている。 投稿にあるRust製、CI pipe・daemon・WebSocket・ACPでの実行、承認ポップアップなしという各主張は、提供されたREADME抜粋では確認できない。READMEは「既定ではguardrailsファイルがなく、役割が許す全ツールを使える」と記載しており、無人実行時はルールを設定する前提を示している。README抜粋が途中で終わるため、未掲載部分の仕様は未確認。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hsianghui/status/2133258720373330229"]
fetched_at: "2026-12-25T19:15:31.937778+00:00"
---

# Octomind

## 出来ること

- READMEによると、Octomindはターミナルで動作するコーディングエージェントで、コードの読み書き、コマンド実行、リポジトリ検索を行う。OpenAI、Anthropic、OpenRouter、DeepSeek、Ollamaなどのプロバイダーに対応すると記載されている。ツール呼び出しごとの承認を求めず、`.agents/guardrails.toml` のルールやスクリプトで制約を設定できる。READMEは、設定ファイルがない既定状態では役割が許す全ツールを使用できると説明している。

## 目的・背景

- READMEは、長時間の作業や人が監視しない実行を想定した設計として、ファイルで定義するガードレール、公開ベンチマーク、再利用可能なエージェント設定、長い会話の圧縮を挙げている。これらの効果やベンチマーク数値はREADME上のプロジェクト説明であり、ここでは独立検証していない。

## 依存関係

- READMEは、既定のインストールでBesydrという別個のクローズドソース・プラグインもダウンロードすると説明している。Besydrは設定で無効化できる。ほかの依存関係は提供されたREADME抜粋から確認できない。

## 実行条件

- READMEはmacOS（Apple Silicon）またはLinuxへのインストールを案内し、Windows、Homebrewなどの選択肢もインストール節にあるとしている。初回起動時にモデルプロバイダーを選択する。README抜粋では対応バージョン、必要なランタイムや詳細なOS条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の例は、`curl -fsSL https://raw.githubusercontent.com/muvon/octomind/master/install.sh | bash` を実行し、プロジェクトディレクトリへ移動して `octomind run developer` を起動する手順。実行確認は行っていない。

## 変更履歴

- 2026-12-25: 初回登録
