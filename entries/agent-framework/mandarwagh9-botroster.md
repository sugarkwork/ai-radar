---
name: "BOTROSTER"
genre: "agent-framework"
url: "https://github.com/mandarwagh9/botroster"
repo: "mandarwagh9/botroster"
license: "Apache-2.0"
stars: 53
language: "Rust"
created: "2026-08-19"
updated: "2026-12-14"
forks: 15
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 14
size_kb: 31234
archived: false
flags: ["unverified"]
risk_notes: "投稿が述べる146個のGrok Botテンプレート、価格、GitHub上の稼働数と、本リポジトリとの関係はREADMEから確認できない。READMEはpre-alphaとし、ハイパーバイザー未実装で、現状のゲストはローカルマシン上のプロセスと説明している。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/Bober_smart/status/2121961401363169571"]
fetched_at: "2026-12-19T06:18:52.697201+00:00"
---

# BOTROSTER

## 出来ること

- 名前付きのAIエージェントが会話・メモリ・スケジュールを保持し、共有コンピューター上のブラウザー、シェル、ファイルシステムを使う。ツール実行の承認、エージェント間の引き継ぎ、グループスレッド、ルーチン、ACP対応エディターとの接続機能をREADMEが説明している。

## 目的・背景

- チャットがリセットされるエージェント環境に対し、永続する会話や作業環境を持つ「teammates」を提供するプロジェクト。READMEによれば、xAIのGrok Botの形を独立して実装したもので、xAIとは無関係で、同社のコードを含まない。

## 依存関係

- README記載のビルド要件はRust 1.89以上。ブラウザーツールにはChromiumまたはChromeが必要で、ない場合はbrowser系ツールが提供されない。実モデルでCLIを使う場合はAPIキーが必要だが、デモには不要。

## 実行条件

- Windows、macOS、Linux向けインストーラーが案内されているが、配布ビルドは未署名。ソースから使う例として、`cargo install --path crates/botroster-cli`、続けて`botroster run --demo --approve auto "prove it"`を実行する手順がある。READMEはpre-alphaと記載し、現状のゲストはローカルマシン上のプロセスで、ハイパーバイザーバックエンドは未実装としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのソース導入例: `cargo install --path crates/botroster-cli`でCLIをインストールし、`botroster run --demo --approve auto "prove it"`を実行する。デモはAPIキー不要。常駐するコンピューターを起動する場合は`botroster up`を使う。

## 変更履歴

- 2026-12-19: 初回登録
