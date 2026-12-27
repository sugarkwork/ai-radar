---
name: "vid2anim"
genre: "3d-motion"
url: "https://github.com/mehulcode12/vid2anim"
flags: ["unverified"]
risk_notes: "READMEは作者による機能・性能の説明で、独立した動作確認ではありません。投稿にある11秒のダンス動画、YBotの52ボーン、Eveの65ボーンという具体的なテスト条件は、確認したREADME本文では照合できません。"
repo: "mehulcode12/vid2anim"
stars: 21
forks: 4
open_issues: 0
size_kb: 76006
language: "Python"
created: "2026-10-13"
updated: "2026-10-19"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 66
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2132000065086435621"]
fetched_at: "2026-12-27T03:47:52.748186+00:00"
---

# vid2anim

## 出来ること

- 動画または写真から人物の動きを追跡し、3Dキャラクターにリターゲットするプロジェクト。READMEにはMediaPipe、DWPose、GVHMRの3エンジン、Blenderアドオン、Web Studio、GLB・BVH出力が記載されています。READMEは複数キャラクターのアーマチュアを同じ参照動画で動かすデモも案内しています。各機能や性能の説明はREADMEに記載された作者側の説明で、独立検証済みではありません。

## 目的・背景

- 既存のBlender、Unreal、Unity、VTuberなどの制作環境で使うことを想定した、動画ベースのモーションキャプチャとキャラクターへのリターゲットを提供するプロジェクトです。READMEは、Mixamo、VRM、Rigify、Unreal Engine Mannequins、Daz3Dなどのリグを対象として挙げています。

## 依存関係

- README本文で確認できた範囲では、実行時の依存パッケージ一覧や各エンジンの完全な導入条件は特定できません。

## 実行条件

- READMEのバッジにはPython 3.10〜3.12、Blender 3.0〜4.2+ LTSとあります。Blenderアドオンを使う場合は、同梱の `plugins/blender/vid2anim_blender.py` をインストールし、3D Viewportのサイドバーから操作する手順が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Blenderで使う場合、READMEの手順は次の通りです。1) アドオン `plugins/blender/vid2anim_blender.py` をインストールする。2) 3D ViewportでNキーを押して `vid2anim` サイドバーを開く。3) シーン内のキャラクターのアーマチュアを選ぶ。4) 参照動画または写真と、MediaPipe・DWPose・GVHMRのいずれかを選ぶ。5) 「Animate Selected Armature」を押す。READMEによると、キーフレームはBlenderのActionに焼き込まれます。

## 変更履歴

- 2026-12-27: 初回登録
