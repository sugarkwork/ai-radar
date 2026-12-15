---
name: "Astraでキャラクター動画からゲーム用アニメーションを作る手順"
genre: "3d-motion"
url: "https://x.com/pwnies/status/2132017162223251689"
published: "2026-12-13"
flags: ["unverified"]
risk_notes: "投稿者はAstraが全工程を実行できると述べているが、Astra・H3・AnyMoveを組み合わせた動作、必要なGPU条件、ゲームへの取り込み結果は独立確認していない。"
type: "article"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/pwnies/status/2132017162223251689"]
fetched_at: "2026-12-15T01:38:26.443422+00:00"
---

# Astraでキャラクター動画からゲーム用アニメーションを作る手順

## テーマ

- キャラクターの動作動画から骨の動きを作り、ゲームに取り込むための投稿者の手順。

## 著者の主張

- 投稿者は、(1) H3でキャラクターの動きを正面と側面から動画にする、(2) AnyMoveで骨の動きに変換する、(3) 骨の動きをゲームに取り込む、という手順を示している。また、H3とAnyMoveを動かせるGPUがあればAstraで全工程を進められると述べている。これらは投稿者の説明であり、独立した性能検証ではない。

## 裏取り・注意点

- リンク先の公式video2rig READMEでは、AI動画からBlenderのリグに動きを再構成し、編集可能なBlender Actionとして出力する別のワークフローが説明されている。投稿のH3・AnyMoveを用いる手順そのものの確認資料ではないため、混同しないこと。投稿者が述べるGPU条件や手順の再現性、ゲームへの取り込み結果は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 投稿者の手順と主張：[元投稿](https://x.com/pwnies/status/2132017162223251689)。関連する公式README：[canitcode/video2rig](https://github.com/canitcode/video2rig/blob/main/README.md)。

## 変更履歴

- 2026-12-15: 初回登録
