---
name: "Pi Orchestrate"
genre: "coding-agent"
url: "https://github.com/nethangabrielb/pi-orchestrate"
repo: "nethangabrielb/pi-orchestrate"
license: "MIT"
stars: 5
language: "TypeScript"
created: "2026-12-14"
updated: "2026-12-17"
forks: 0
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 236
archived: false
flags: ["unverified"]
risk_notes: "READMEは実行役がサンドボックス化されず、同じディレクトリと環境を使うと明記している。ファイル制限や検証コマンドはモデルへの指示であり、強制される権限ではない。実行結果や効果は独立検証していない。README記載の動作確認対象はPi 1.10.0。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2133094996874027482"]
fetched_at: "2026-12-26T07:01:56.865736+00:00"
---

# Pi Orchestrate

## 出来ること

- Pi内でオーケストレーターと実行役に別々のモデルを設定し、オーケストレーターがプロジェクトを調査して作業内容を準備し、実行役が編集やチェックを行う。実行役の報告、チェック結果、Git差分をオーケストレーターが確認する。割り当ては一度に一件ずつ順次実行される。

## 目的・背景

- 調査から変更のレビューまでを一つのモデルに導かせ、実装とチェックを別のモデルに委任する用途。READMEは、並列ワーカーが独立タスクを同時に行う構成との使い分けを説明している。利用料の節約になるかはプロバイダー、タスク、修正回数によるとREADMEに記載されている。

## 依存関係

- Node.js 22.19以降、PATH上のPi、仮想モデルに対応したPiが必要。READMEではPi 1.10.0でテストしたと記載。実行役は子Piプロセスとして起動し、Piの既定ツール設定を利用する。

## 実行条件

- 実行役はサンドボックス化されず、オーケストレーターと同じ作業ディレクトリ・ファイルおよび環境を使う。編集可能パスや検証コマンドはモデルへの指示で、強制権限ではない。Codemodeを使う場合は、親だけでなくPiの既定ツールで有効にするようREADMEが案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:@nethangabrielb/pi-orchestrate` でインストールする。2. Piを起動し、`/orchestrate` を実行してオーケストレーター役と実行役のモデルを選ぶ。モデルが表示されない場合は先に `/login` を使う。3. `/orchestrate on`、続けて `/orchestrate status` を実行し、Activeと両モデルが表示されることを確認する。4. READMEの例では、신뢰するチェックアウトでREADMEの相対リンク確認を読み取り専用タスクとして依頼する。

## 変更履歴

- 2026-12-26: 初回登録
