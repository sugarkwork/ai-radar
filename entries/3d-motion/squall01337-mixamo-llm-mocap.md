---
name: "Mixamo LLM Mocap"
genre: "3d-motion"
url: "https://github.com/squall01337/mixamo-llm-mocap"
repo: "squall01337/mixamo-llm-mocap"
license: "unknown"
stars: 481
language: "Python"
created: "2026-08-17"
updated: "2026-09-26"
forks: 94
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 11649
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・品質の説明は作者の主張で、独立した動作確認や実用性の確認はしていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/BeyondTheBoxCN/status/2128836737036329216"]
fetched_at: "2026-12-06T06:38:28.462842+00:00"
---

# Mixamo LLM Mocap

## 出来ること

- READMEによると、ロックカメラで撮影または生成した動画からポーズを推定し、Mixamoキャラクター向けのFKアニメーションを作成する。既定の経路ではGVHMRのSMPL-X関節回転をMixamoリグへリターゲットし、Blenderをヘッドレス実行してアクションを保存またはレンダリングする。READMEには二人の動作を扱う経路も記載されている。これらの機能・品質の説明は作者の記述であり、独立検証済みではない。

## 目的・背景

- READMEは、手作業での骨格設定やモーションキー作成を避け、動画からMixamo形式のアニメーションを作ることを目的として説明している。

## 依存関係

- READMEのQuickstartはBlenderを使用する。依存関係の詳細はREADMEからリンクされたdocs/INSTALL.mdに記載されるが、添付資料には含まれていないため、この資料だけでは確認できない。

## 実行条件

- READMEのバッジにはBlender 5.1以上、CUDA約8GB VRAMとある。実行条件の詳細は添付READMEだけでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartにあるSMPL-X経路の例：1) `blender --background --python pipeline\setup_rig.py -- --fbx ybot.fbx --out ybot_rest.blend` でリグシーンを作成。2) `tools\GVHMR\.venv\Scripts\python.exe pipeline\estimate_pose_gvhmr.py --video plates\<name>\<name>.mp4 --out plates\<name>\landmarks.json --smplx-only` で動画を処理。3) `python pipeline\retarget_smplx.py --spec action_specs\<name>.json` を実行。4) README記載の `blender -b ... pipeline\bl_motion.py -- apply ...` コマンドでアクションを適用・保存。5) `python pipeline\render_review.py --spec action_specs\<name>.json --clip clips\<clip>` と `python pipeline\eval_fidelity.py --spec action_specs\<name>.json --clip clips\<clip>` を実行する。Specにはname、action_name、clip_dir、landmarks、fpsが必要とREADMEにある。

## 変更履歴

- 2026-12-06: 初回登録
