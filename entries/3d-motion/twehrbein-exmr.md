---
name: "ExMR"
genre: "3d-motion"
url: "https://github.com/twehrbein/ExMR"
repo: "twehrbein/ExMR"
license: "unknown"
stars: 205
language: "Python"
created: "2026-10-20"
updated: "2026-12-14"
forks: 24
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 33
size_kb: 9452
archived: false
flags: ["unverified"]
risk_notes: "READMEでライセンスは確認できません。投稿文の「リターゲット時に足が固定される」という効果はREADMEの記載から確認できないため、効果としては掲載しません。READMEに記載された速度・精度の説明は作者による報告で、独立実測ではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/dextune/status/2130361769474589006"]
fetched_at: "2026-12-29T01:05:47.700789+00:00"
---

# ExMR

## 出来ること

- 単眼動画から3Dの全身・手・足のモーションを推定し、SMPL-Xパラメータと関節、ワールド座標系のモーションを出力します。READMEにはBlenderで利用できるAMASS形式のSMPL-Xファイル、BVH、Blender経由のUnity・Unreal向けFBX出力が記載されています。

## 目的・背景

- 作者は、単眼動画から手足の細かな動きを復元する課題に対し、全身モーション推定の後に足と手の専用refinementモジュールで局所的な情報を再評価する手法として説明しています。

## 依存関係

- READMEではLinuxとNVIDIA GPUを前提とし、GPUメモリは約8 GB、CUDA 12.8向けドライバーは570以上とされています。SAM 3D Bodyの重みはHugging Faceでアクセス申請と承認が必要です。詳細な依存パッケージとインストール手順はREADMEが案内する docs/INSTALL.md を参照してください。

## 実行条件

- README記載の例では、通常の動画に `python tools/demo.py --video path/to/video.mp4`、固定カメラには `-s` を追加します。平坦な地面を仮定できる場合は `--snap_to_ground` を指定できます。`--export_fps` で出力モーションのフレームレートを指定します。オンラインデモはインストール不要で、最大20秒の動画を処理するとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 依存関係とSAM 3D Bodyのアクセスを準備した後、リポジトリのREADMEにあるQuick Startに従い `python tools/demo.py --video path/to/video.mp4` を実行します。固定カメラ映像では `-s` を付けます。結果は `outputs/<動画名>/` に保存され、Blender向けには `<動画名>_amass.npz` を利用します。

## 変更履歴

- 2026-12-29: 初回登録
