---
name: "Grok Bot Architecture"
genre: "agent-framework"
url: "https://github.com/tiagovilasboas/grok-bot-architecture"
repo: "tiagovilasboas/grok-bot-architecture"
license: "MIT"
stars: 69
language: "JavaScript"
created: "2026-09-07"
updated: "2026-11-10"
forks: 19
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 41
size_kb: 445
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はSpaceXAIが146個のGrok Botテンプレートを配布し、通常価格28,700ドルと主張するが、このリポジトリのREADMEは独立したMITライセンスの参照アーキテクチャで、Grok Bot製品のソースコードを含まず、xAIと非提携と説明している。 このリポジトリはGrok Bot製品のソースコードやテンプレート配布物ではなく、xAIやCursorとも非提携とREADMEに記載。README記載の手順・機能の実用性は独立検証していない。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/Bober_smart/status/2121961401363169571"]
fetched_at: "2026-12-19T06:15:23.543838+00:00"
---

# Grok Bot Architecture

## 出来ること

- AIエージェントチームを、役割ごとの責務、型付きハンドオフ、共有状態、人間の承認ゲート、MCPコネクタで構成する参照アーキテクチャ。Grok Bot向け手順には、コーディネーターと専門Botの作成、9つの役割スキルの導入、承認ポリシー設定、ウォークスルーが含まれる。汎用手順では契約データの検証や承認ライフサイクルを確認できる。

## 目的・背景

- 権限・認証情報・コンテキストの境界が異なる複数の仕事を、エージェントの役割分担と明示的な承認で調整するための独立した参照設計。READMEではモデル・フレームワーク非依存とされ、単一担当者が単一リポジトリを扱う場合には単一エージェントで足りる可能性も述べている。

## 依存関係

- READMEによれば外部パッケージ、認証情報、APIキーは不要。

## 実行条件

- 汎用チェックにはBashとNode.jsを使う手順が掲載されている。Grok Bot向けの適用手順にはGrok Botと、Cursorプラグイン経由または直接貼り付けによるスキル導入が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 汎用手順: `git clone https://github.com/tiagovilasboas/grok-bot-architecture.git`、`cd grok-bot-architecture`、`bash scripts/check.sh`。個別のハンドオフ・割り込み記録は `node scripts/validate-handoff.mjs /path/to/handoff.json`、`node scripts/validate-interrupt.mjs /path/to/interrupt.json` で検証できる。これらのチェッカーはファイル形式を検証するもので、人間の承認者を認証したり副作用を実行したりするものではない。

## 変更履歴

- 2026-12-19: 初回登録
