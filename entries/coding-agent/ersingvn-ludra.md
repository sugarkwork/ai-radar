---
name: "Ludra"
genre: "coding-agent"
url: "https://github.com/ersingvn/ludra"
repo: "ersingvn/ludra"
license: "MIT"
stars: 25
language: "TypeScript"
created: "2026-10-24"
updated: "2026-12-19"
forks: 2
open_issues: 0
commits_30d: 20
commit_cadence: "daily"
commits_90d: 100
size_kb: 4187
archived: false
flags: ["unverified"]
risk_notes: "機能や品質に関する効果の記述は公式READMEの説明に基づき、独立した実機検証ではありません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/slot_yameta/status/2131829885647954101"]
fetched_at: "2026-12-27T07:58:08.366486+00:00"
---

# Ludra

## 出来ること

- READMEによると、LudraはAIエージェント向けの2D・3Dゲームエンジンです。シーンをJSONで扱い、`check`、ヘッドレス実行の`play`、スクリプト入力とアサーションによる`test`、品質レビュー用の`review`などを提供すると説明されています。READMEは、シミュレーションが固定ステップで決定的に動作すると述べています。

## 目的・背景

- ゲーム制作エージェントがエディター操作や人手の確認に頼らず、ゲームを作成・実行・テストできるようにすることを目的としているとREADMEに記載されています。

## 依存関係

- READMEはThree.js、Rapier、Web Audio、GLSL、Canvasを利用可能な技術として挙げています。個別の依存パッケージ一覧やバージョン条件は、提供されたREADME本文からは確認できません。

## 実行条件

- README記載の必要条件はNode.js 22.18以上です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmから試す場合は、`npx @ludra/cli new my-game`で作成し、`npx @ludra/cli play my-game --inputs "right:1s, jump:0.4s" --ascii`で実行、`npx @ludra/cli dev my-game`でブラウザー上の開発画面を起動する手順がREADMEにあります。

## 変更履歴

- 2026-12-27: 初回登録
