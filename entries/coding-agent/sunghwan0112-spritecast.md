---
name: "SpriteCast"
genre: "coding-agent"
url: "https://github.com/Sunghwan0112/spritecast"
repo: "Sunghwan0112/spritecast"
license: "MIT"
stars: 668
language: "Python"
created: "2026-11-03"
updated: "2026-12-20"
forks: 75
open_issues: 2
commits_30d: 73
commit_cadence: "daily"
commits_90d: 100
size_kb: 958370
archived: false
flags: ["unverified"]
risk_notes: "料金の説明は元投稿とREADMEで異なる。投稿は歩行キャラクター1体あたり描画費約2.2ドルとTripo 75クレジット、READMEは経路によりマネキン約0.75ドル、Tripoモデル約3ドルと記載している。条件や算定範囲は確定できないため、利用前に最新料金と必要クレジットを確認すること。機能や出力の品質はREADME上の作者説明であり、独立した実用・再現性の検証はない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Ryrenz/status/2122964528312811692"]
fetched_at: "2026-12-23T19:18:29.424089+00:00"
---

# SpriteCast

## 出来ること

- 公式READMEは、Claude Code skillとして、イラストからゲーム用2Dスプライトを作る機能を説明している。アイソメトリックまたは横スクロール視点、ペイント調またはピクセルアートに対応し、歩行・戦闘・詠唱などの動きや各フレームの影を作ると記載。これらはREADMEにある作者の説明で、独立した品質評価ではない。

## 目的・背景

- READMEは、3Dから身体構造・動き・角度・影を得て、画像モデルで描画する仕組みとして紹介している。作者は、フレーム間のキャラクターの一貫性やゲームのカメラ角度への適合を目的として説明している。

## 依存関係

- READMEによると、Claude Code上で利用し、描画には利用者自身のOpenAIキーを使う画像モデルを利用する。Tripoを使う3Dモデル経路も説明されている。料金と必要クレジットは経路によって異なる旨が記載されている。

## 実行条件

- READMEは、ツールは利用者のコンピューター上で動き、描画のみOpenAIへ送られると説明している。OS、必要なランタイムやバージョン、ハードウェア条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式README記載のClaude Codeでの導入コマンド：

```text
claude plugin marketplace add Sunghwan0112/spritecast
claude plugin install spritecast@spritecast
```

導入後、READMEはキャラクター画像を指定して「Make her walk in 8 directions」のように依頼する例を示している。また、キーなしで試すには「try SpriteCast」とClaudeに依頼する案内がある。無料利用条件の詳細は確認できない。

## 変更履歴

- 2026-12-23: 初回登録
