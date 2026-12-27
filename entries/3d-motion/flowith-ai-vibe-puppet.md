---
name: "vibe-puppet"
genre: "3d-motion"
url: "https://github.com/flowith-ai/vibe-puppet"
repo: "flowith-ai/vibe-puppet"
license: "MIT"
stars: 43
language: "JavaScript"
created: "2026-12-10"
updated: "2026-12-12"
forks: 5
open_issues: 0
commits_30d: 28
commit_cadence: "daily"
commits_90d: 28
size_kb: 1476640
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された手順・数値・効果は作者側の説明で、独立した動作確認は未実施。Candelaの比較値はREADME上の監査報告であり、独立実測値ではない。添付READMEの記載範囲では、実行条件や依存関係の全容は確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2132075562793410804"]
fetched_at: "2026-12-27T00:59:30.283321+00:00"
---

# vibe-puppet

## 出来ること

- 1枚のキャラクター画像から、目・眉・唇などを元画像から切り出したレイヤー式パペットを作り、髪や翼などの動き、リップシンク、VTuber映像、ホロカードなどに利用する構成をREADMEが紹介している。READMEではCandelaのイヤリングを髪から切り出し、隠れていた髪を補い、ランタイムで減衰振り子として動かす手順も説明している。これらの機能・効果はREADMEに記載された作者側の説明で、独立検証はない。

## 目的・背景

- レイヤー画像を動かすと、元絵では隠れていた部分が見えたり、生成されたパーツと元絵に差が出たりする問題に対し、静止時の表示を元画像に合わせるリグ構築と監査の手順をREADMEが説明している。

## 依存関係

- 添付READMEの範囲では、依存パッケージの全容を確認できない。

## 実行条件

- 添付READMEの範囲では、OS、ランタイムのバージョン、必要な外部サービスやアカウントなどの全条件を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `build-rig.mjs --lock` と `cut/lock.mjs` で目・眉・唇を元画像から切り出し、静止時に見える画素を元画像に合わせる。`npm run audit -- cases/<n>` で、静止画との差が10/255を超える64pxセル、継ぎ目、20ポーズなどを確認する。READMEはCandelaについて、ロック前191/2,752セル、ロック後0と報告している。実行環境での再現性や数値は独立確認していない。

## 変更履歴

- 2026-12-27: 初回登録
