---
name: "3d-animator-skill"
genre: "3d-motion"
url: "https://github.com/studioigor/3d-animator-skill"
repo: "studioigor/3d-animator-skill"
license: "MIT"
stars: 60
language: "Python"
created: "2026-10-14"
updated: "2026-10-14"
forks: 12
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 5283
archived: false
flags: ["unverified"]
risk_notes: "READMEの数値例や機能説明は作者の記載に基づき、独立した動作確認はしていない。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/0xclayo/status/2120854293003542658"]
fetched_at: "2026-12-12T09:43:04.006551+00:00"
---

# 3d-animator-skill

## 出来ること

- キャラクターのリギング、モーション選定・計測、ロコモーション、顔のアニメーションとリップシンク、Unity向け統合、レビューを支援するClaude Code向けスキル。READMEでは、bvh_probe.pyによるモーションの速度・ケイデンス・接地の計測、lipsync.pyによる音声と台詞からの60 fps ARKitカーブ生成、apply_face_curves.pyによるBlenderリグへの適用などを説明している。

## 目的・背景

- READMEによれば、計測で問題を特定し、修正し、同じ時刻で数値とともに前後を提示する流れでキャラクターの動きを仕上げる。数値例と効果は作者による説明。

## 依存関係

- 必須要件としてClaude Code、Python 3.9以上、Blender 4.2以上、ffmpegを記載。タスクによりMPFB、whisperまたはmlx-whisper、espeak-ng、mediapipeが任意で必要。

## 実行条件

- README記載ではBlenderはヘッドレス実行可能。Unity向けのエンジン説明があり、Blenderとデータ処理部分は任意のエンジンで利用できるとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- エージェントに `Install the skill 3d-animator https://github.com/studioigor/3d-animator-skill` と指示し、インストール後に `/3d-animator` を実行してキャラクターと動作内容を伝える。

## 変更履歴

- 2026-12-12: 初回登録
