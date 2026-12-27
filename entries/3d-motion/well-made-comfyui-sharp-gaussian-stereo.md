---
name: "ComfyUI-SHARP-Gaussian-Stereo"
genre: "3d-motion"
url: "https://github.com/Well-Made/ComfyUI-SHARP-Gaussian-Stereo"
repo: "Well-Made/ComfyUI-SHARP-Gaussian-Stereo"
license: "unknown"
stars: 26
language: "JavaScript"
created: "2026-11-26"
updated: "2026-12-17"
forks: 12
open_issues: 0
commits_30d: 40
commit_cadence: "daily"
commits_90d: 45
size_kb: 842
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはAPI情報でunknown。READMEにもライセンス条件の記載を確認できないため、利用・再配布条件は不明。実機での動作や再現性は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2132030265270653207"]
fetched_at: "2026-12-27T01:51:42.127674+00:00"
---

# ComfyUI-SHARP-Gaussian-Stereo

## 出来ること

- ComfyUIの画像にApple SHARPを適用してGaussian Splatを生成し、ブラウザー上でステレオまたはモノ表示する。IMAGE出力は実行時点のビューアー表示を画像として取得し、SPLAT出力は互換ノードで後続処理できるGaussianデータを渡す。PLY、SPZ、KSPLAT形式での書き出しにも対応するとREADMEに記載。

## 目的・背景

- READMEによると、SHARPは単一画像から小さな視点移動向けの表現を推定するview-synthesisモデルで、全シーン生成や複数視点再構成を目的としない。1枚の写真に含まれる情報からコンパクトな3D表現を推定する。

## 依存関係

- 動作にはComfyUI、対応するPyTorchビルド、CUDA対応GPU、ComfyUI CoreのネイティブGaussian SPLAT型とGaussian Splatノードが必要。NumPyは通常ComfyUIに含まれ、チェックポイント取得用にhuggingface_hubをrequirements.txtに記載。Python、PyTorch、CUDA、モデル重みは同梱されない。

## 実行条件

- README記載のチェックポイントは約2.7 GBで、初回利用時にAppleのHugging Faceリポジトリから自動取得される。モデル実行時の既定精度はFP16。メモリ使用量と性能は精度、ComfyUI設定、GPUの空きメモリに依存する。IMAGE出力の初期キャプチャには実行中にComfyUIのブラウザータブを開いておく必要があり、処理は1回につき画像またはSPLATを1項目扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをComfyUI/custom_nodes/ComfyUI-SHARP-Gaussian-Stereoへ配置し、ComfyUI環境でrequirements.txtの依存関係を導入してComfyUIを再起動する。画像から生成する場合は「(Down)Load SHARP Model」のmodel_configと単一のIMAGE入力を「SHARP Gaussian Stereo Preview」へ接続する。既存データを表示する場合は「Use SPLAT as input」を有効にし、SPLAT入力またはPLY、SPLAT、KSPLAT、SPZのファイルパスを指定する。このモードではSHARPモデルを使わない。

## 変更履歴

- 2026-12-27: 初回登録
