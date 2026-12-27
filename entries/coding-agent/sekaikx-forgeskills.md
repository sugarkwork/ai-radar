---
name: "ForgeSkills"
genre: "coding-agent"
url: "https://github.com/sekaikx/ForgeSkills"
repo: "sekaikx/ForgeSkills"
license: "Apache-2.0"
stars: 46
language: "Python"
created: "2026-10-23"
updated: "2026-10-29"
forks: 6
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 725
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載に基づく登録です。紹介された手順の実用性や再現性は独立に確認していません。READMEはキャラクター制作例が0.85の合格基準に達しなかったと明記しています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2132045361799987518"]
fetched_at: "2026-12-27T01:39:15.842667+00:00"
---

# ForgeSkills

## 出来ること

- READMEによると、コード作成、Blender操作、ゲームアセット制作を行うエージェント向けに28件の手順を収録。参照画像に合わせる制作では、一定のカメラからレンダーし、目標画像と比較して、差分の原因を一つずつ修正し、再比較する流れを案内しています。READMEはシルエット、パレット、フレーム時間などを測定例として挙げています。

## 目的・背景

- 作業の完了を保存成功や自己評価だけで判断せず、レンダーやメッシュなどの成果物を確認してから次の工程へ進めることを狙った手順集です。README掲載のキャラクター例では開始スコア0.46を示し、0.85の基準に届かなかった結果も残していると説明しています。

## 依存関係

- READMEに依存パッケージの一覧や必要な外部ツールのバージョンは記載されていません。

## 実行条件

- READMEはエージェントが手順を選んで利用する形を説明していますが、対応エージェント、OS、必要なBlender版などの条件は記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の基本ループは「measure → build → render → compare → fix one thing → repeat」。参照画像に合わせる場合は `gamedev-reference-reconstruction` から `gamedev-visual-iteration` へ進む案内があります。

## 変更履歴

- 2026-12-27: 初回登録
