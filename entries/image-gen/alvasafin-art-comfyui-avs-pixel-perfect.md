---
name: "AVS Pixel Perfect for ComfyUI"
genre: "image-gen"
url: "https://github.com/alvasafin-art/ComfyUI-AVS-Pixel-Perfect"
flags: ["unverified"]
risk_notes: "unverified。実用・再現性は未確認。比較結果は作者の提示による。微小な変更は変動と判定される場合があり、同じ領域の再編集では質感が変わる可能性がある。READMEはMITライセンスと記載しているが、LICENSE本文は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "alvasafin-art/ComfyUI-AVS-Pixel-Perfect"
stars: 14
forks: 2
open_issues: 0
size_kb: 27846
language: "Python"
created: "2026-12-19"
updated: "2026-12-22"
archived: false
license: "unknown"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Machinedelusion/status/2135580404568531034"]
fetched_at: "2026-12-23T10:49:09.965587+00:00"
---

# AVS Pixel Perfect for ComfyUI

## 出来ること

- ComfyUIで局所的な画像編集の変更領域を自動検出し、その外側と境界のブレンド領域以外の画素を参照画像から復元する。手動マスクは不要。continue_from_lastで直前の復元結果を次の編集に使用できる。

## 目的・背景

- 作者は、連続編集で背景や細部に生じる変化を抑える用途を説明している。READMEには5回の編集比較が掲載されている。全画像の色調変更などでは復元を使わずデコード結果を直接利用することを推奨している。

## 依存関係

- ComfyUI、requirements.txt記載の依存パッケージ。READMEによると、cv2.SIFT_createが利用可能な環境では不足しているNumbaのみを追加できる。

## 実行条件

- 編集モデルが準備済み寸法のRGB画像を返すワークフロー。RestoreはCPUで動作する。RGBA出力はSplit Image with AlphaでRGBを取り出す。continue_from_lastの保存結果はComfyUI再起動時に消える。OSの指定はREADMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIのcustom_nodesでリポジトリをcloneし、ComfyUI用Pythonでrequirements.txtをpip installする。ComfyUIを再起動し、Prepareを編集モデルの前に配置する。Prepareのimageを編集処理へ、frameをRestoreのframeへ接続する。VAE DecodeのRGB出力をRestoreのimageへ接続し、結果を保存またはプレビューする。必要に応じてPrepareのwidth・heightを生成サイズに接続する。連続編集時はcontinue_from_lastを有効にしてプロンプトを更新しQueueを実行する。

## 変更履歴

- 2026-12-23: 初回登録
