---
name: "H3 Image to Full-Sphere 3D Gaussian Splat v2 (ComfyUI)"
genre: "3d-motion"
url: "https://huggingface.co/tazmannner/H3-Image-to-Splat"
model: "tazmannner/H3-Image-to-Splat"
license: "mit"
flags: ["unverified"]
risk_notes: "投稿者はRTX 4090で初回パスに31.7分かかったと報告している。READMEの時間目安はRTX 5090での記載であり、4090での所要時間や投稿者の実行結果は独立検証されていない。"
downloads: 0
likes: 139
created: "2026-12-07"
updated: "2026-12-09"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/SlipperyGem/status/2132454482625925506"]
fetched_at: "2026-12-26T17:00:19Z"
---

# H3 Image to Full-Sphere 3D Gaussian Splat v2 (ComfyUI)

## 出来ること

- README記載のComfyUIワークフローは、1枚の画像から全周方向の3D Gaussian splatを作成し、ComfyUI内のビューアで確認する構成。Stage 1でベースを生成し、Stage 2で追加のガイド画像を使った精細化を行うAIOワークフローも用意されている。

## 目的・背景

- 作者の説明では、床のない中立背景と追加のカメラガイドを使い、被写体の下側も含めてカメラを回せる全周形状を目指している。READMEに記載された画質・形状改善の数値や効果は作者の説明で、独立実測ではない。

## 収録ファイル

- ページにStage 1、Stage 2、両段階を実行するAIO、保存済みPLY用ビューアの各ワークフローJSONへのリンクがある。ComfyUI-H3-Splat、ComfyUI-H3-RelayHires、ComfyUI-H3-FastDerope等のカスタムノードと複数の外部モデルもセットアップ対象として列挙されている。

## 実行条件

- README記載のテスト環境はLinux、PyTorch 2.13、CUDA 13.0、RTX 5090（VRAM 32 GB）、RAM 92 GB。最新のComfyUI core、CUDA toolkitのnvcc、ffmpeg、ffprobeが必要とされ、初回実行時にgsplatをコンパイルしVGGT-1Bを自動取得する。依存する各モデルには個別ライセンスがあり、VGGT-1Bは非商用ライセンスと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEのSetup手順に従ってComfyUIのcustom_nodesへ指定リポジトリを取得し、記載されたrequirementsをインストールする。必要モデルを指定フォルダへ配置した後、WorkflowsのAIO JSONでStage 1とStage 2を実行するか、各段階のJSONを個別に使う。記載された所要時間はRTX 5090でAIO約38〜45分、各段階約18〜22分。投稿者は別途、RTX 4090で初回パス31.7分と報告している。

## 変更履歴

- 2026-12-26: 初回登録
