---
name: "pi-tsp"
genre: "coding-agent"
url: "https://github.com/MadeBy561/pi-tsp"
repo: "MadeBy561/pi-tsp"
stars: 8
forks: 1
open_issues: 0
size_kb: 7205
language: "TypeScript"
created: "2026-11-09"
updated: "2026-11-15"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 44
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2122947972052771227"]
fetched_at: "2026-12-23T22:23:52.640848+00:00"
---

# pi-tsp

## 出来ること

- Tern内でPiの会話をMarkdown、ツールカード、差分、サブエージェント行として表示する。READMEによると、モデル・推論強度・セッションの選択、承認パネル、入力履歴にも対応する。Tern外では通常のPiを起動する。

## 目的・背景

- Piのエージェント処理を維持しながら、TernのネイティブUIで会話を表示する。作者の説明では、Piを改変せず、RPCイベントを会話モデルに変換してTernへ描画する。

## 依存関係

- Node.js 22.19以上、モデル設定済みのPi 1.4以上（PATH上）、Tern 0.9.20以上。サブエージェント表示にはpi-subagentsまたは@tintinweb/pi-subagentsを任意で追加する。

## 実行条件

- ネイティブUIはTernのagent block内で起動する。初回にPiのモデル設定をコピーし、状態を~/.pi-tsp/に保存する。READMEではTern 0.9.20を当該リリースの確認版としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js、Pi、Ternの条件を満たし、Piにモデルを設定する。
2. `npm install -g github:MadeBy561/pi-tsp` を実行する。
3. Ternのagent block内で `pi-tsp` を起動する。

## 変更履歴

- 2026-12-23: 初回登録
