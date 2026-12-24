---
name: "ABot-Recon"
genre: "3d-motion"
url: "https://huggingface.co/acvlab/ABot-Recon"
model: "acvlab/ABot-Recon"
license: "apache-2.0"
downloads: 551
likes: 30
created: "2026-08-26"
updated: "2026-09-01"
flags: ["unverified"]
risk_notes: "KITTI-02の24.45 FPS・6.71 GiBは作者README記載の評価値で、設定は504×280・NVIDIA H100、入力保存領域を除外。独立実測ではない。READMEによるとコードはApache-2.0だが、重みは別のMODEL_LICENSE.mdに従うため、重みの利用条件は同ファイルで要確認。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2123154778926514371"]
fetched_at: "2026-12-24T07:44:11Z"
---

# ABot-Recon

## 出来ること

- 固定12フレームの局所コンテキストで、動画から各フレームの点群と隣接フレーム間の相対姿勢を推定し、順次合成して全体のカメラ軌跡と3D再構成を得る。作者READMEはKITTI-02のストリーミング効率を24.45 FPS・6.71 GiBと報告している（504×280、NVIDIA H100、入力保存領域を除外）。

## 目的・背景

- 作者READMEでは、長距離の学習済み状態を保持せず、直前11フレームのKV特徴をキャッシュする方式として説明されている。局所予測を逐次合成することで、モデル状態メモリとフレームごとの計算量が動画の経過長に依存しない設計としている。

## 収録ファイル

- Hugging Faceのモデルカードから重みを配布。作者GitHubリポジトリには推論コード、評価関連の案内、可視化スクリプトがある。コードと重みのライセンス条件は別扱い。

## 実行条件

- 作者README記載の構成はLinux、Python 3.10以上、PyTorch 2.5.1、CUDA 12.1。公開時の環境はNVIDIA A100で検証したと記載され、KITTI-02性能評価にはNVIDIA H100を使用。FlashInferが利用可能な場合はKVキャッシュ演算に使い、利用できない場合はPyTorch SDPAへフォールバックする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの最小例では、画像をファイル名順に並べ、`python demo.py --image-dir examples/images --output-dir outputs/demo --attention-backend auto --no-loop-closure` を実行する。画像ファイル名はゼロ埋めを推奨。出力オプションによりカメラ軌跡、相対姿勢、局所点群、信頼度マップ、全体点群を保存できる。

## 変更履歴

- 2026-12-24: 初回登録
