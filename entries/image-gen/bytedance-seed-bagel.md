---
name: "BAGEL"
genre: "image-gen"
url: "https://github.com/ByteDance-Seed/Bagel"
repo: "ByteDance-Seed/Bagel"
license: "Apache-2.0"
stars: 6236
language: "Python"
created: "2025-04-17"
updated: "2026-05-04"
forks: 538
open_issues: 155
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1991
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xclayo/status/2135013039644496187"]
fetched_at: "2026-12-22T07:46:11.124449+00:00"
---

# BAGEL

## 出来ること

- 公式READMEは、BAGELをマルチモーダル理解・生成モデルと説明し、画像編集や自由形式の視覚的操作などの能力を著者の主張として紹介しています。性能・効果はREADME上の説明であり、ここでは独立に検証していません。

## 目的・背景

- 大規模な画像・言語などの交互データで学習した、7Bのアクティブパラメータ（合計14B）のオープンソース基盤モデルとして紹介されています。

## 依存関係

- README抜粋から依存パッケージの全容は確認できません。

## 実行条件

- READMEのQuick Startは環境設定から始まりますが、提供されたREADME本文はコマンド途中で途切れており、完全な実行条件は確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのNoticeにある推論設定の目安：cfg_text_scaleは通常4.0–8.0、cfg_image_scaleは1.0–2.0、cfg_intervalは[0.4, 1.0]、num_timestepsは通常50。編集画像がぼやける場合は、global CFG-Renormを試すかcfg_renorm_minまたはcfg_scaleを下げる方法が記載されています。実用上の再現性は未確認です。

## 変更履歴

- 2026-12-22: 初回登録
