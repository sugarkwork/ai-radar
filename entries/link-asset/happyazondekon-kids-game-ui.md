---
name: "Kids Game UI"
genre: "link-asset"
url: "https://github.com/Happyazondekon/kids-game-ui"
repo: "Happyazondekon/kids-game-ui"
license: "MIT"
stars: 4
language: "Python"
created: "2026-12-23"
updated: "2026-12-23"
forks: 1
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 4679
archived: false
flags: ["unverified"]
risk_notes: "README記載の「新しいspriteを5〜15秒で作成」は作者の説明で、独立した実測ではない。実用性と再現性は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136643162802127308"]
fetched_at: "2026-12-26T04:30:02.113700+00:00"
---

# Kids Game UI

## 出来ること

- READMEによると、177点のsprite・scene、ホーム／クイズ／レベルマップ／ショップ／報酬の5画面テンプレート、CSSとFlutterのUI部品、Blenderの素材・ライト・カメラ・15種類のレシピを収録。ライブラリにないオブジェクトをBlenderで作る手順も案内している。新しいspriteの作成時間は作者の説明であり、独立検証されていない。

## 目的・背景

- 子ども向けゲームや学習アプリを、3Dの「bubble」調で設計するためのagent skillとして公開。READMEでは、作者が子ども向け算数アプリMathsCoolを再設計する中で制作したと説明している。

## 依存関係

- README記載のBlender素材生成経路では、`pip install bpy pillow`、またはBlender 4.2以降が必要。

## 実行条件

- Claude CodeではREADME記載のplugin marketplace／plugin installコマンドで導入できる。他のskill対応agentでは`skills/kids-game-ui`をskillフォルダへコピーする方法が案内されている。Blender経路のPython条件はREADMEにPython 3.13と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 3D素材はCC BY 4.0。コードのMITライセンスとは別。（出典: https://github.com/Happyazondekon/kids-game-ui）
商用利用: READMEでは商用ゲームでの素材利用可と説明。素材そのものの再配布条件はREADMEの引用箇所だけでは確認できない。（出典: https://github.com/Happyazondekon/kids-game-ui）
クレジット表記: 商用ゲーム利用時、README指定のクレジット表記が必要。（出典: https://github.com/Happyazondekon/kids-game-ui）
対応ファイル形式: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeでは`/plugin marketplace add Happyazondekon/kids-game-ui`、続けて`/plugin install kids-game-ui@heyhappy`を実行し、skillを使う依頼を入力する。他のagentでは`skills/kids-game-ui`をskillフォルダにコピーする。

## 変更履歴

- 2026-12-26: 初回登録
