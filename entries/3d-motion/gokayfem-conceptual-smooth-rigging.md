---
name: "Conceptual Smooth Rigging"
genre: "3d-motion"
url: "https://github.com/gokayfem/conceptual-smooth-rigging"
repo: "gokayfem/conceptual-smooth-rigging"
license: "unknown"
stars: 89
language: "Python"
created: "2026-12-25"
updated: "2026-12-25"
forks: 7
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 16223
archived: false
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載を確認できず、商用利用条件は不明。投稿文の「写実・アニメ・カートゥーン7〜8種類で問題なかった」という主張はREADMEで確認できない。READMEは股関節の装甲のめり込みと脇の交差が残ると記載している。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/aiyabai1219/status/2136641641951961414"]
fetched_at: "2026-12-26T07:58:29.479039+00:00"
---

# Conceptual Smooth Rigging

## 出来ること

- READMEでは、エージェントがシーンを作成し、参照から編集可能な動きを作り、形状を保てないリグを修正する用途を案内している。手足と小道具・環境の接触、関節の変形確認、動作全体のチェックに使うプロンプト例がある。

## 目的・背景

- キャラクターの動きとシーン環境の接触を含め、動作全体を確認しながらBlenderアニメーションを作るエージェント向けワークフロー。READMEは、シーンを作る場合、参照を編集可能な動きにする場合、形状が崩れるリグを修正する場合を主な用途として挙げている。

## 依存関係

- スキルの導入にはNode.js 22.20以上とGitが必要。Blenderシーンの作成・変更には、エージェントが対象ファイルへアクセスできることと、ローカルのBlender実行ファイルが必要。

## 実行条件

- README記載の導入コマンドは `npx skills add gokayfem/conceptual-smooth-rigging`。インストール後、新しいチャットでスキルを選び、シーンを添付するかパスを指定して依頼する。Blender 5.2.2で開く手順が示されたサンプル `Warrior.blend` も案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- アニメーションプロジェクトで `npx skills add gokayfem/conceptual-smooth-rigging` を実行し、`conceptual-smooth-rigging` と利用するエージェントを選ぶ。新しいチャットでシーンを添付するかパスを指定し、READMEの例のように問題のある動作区間、確認したい部位、接地や視点などの条件を伝える。

## 変更履歴

- 2026-12-26: 初回登録
