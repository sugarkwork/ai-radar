---
name: "VG3R"
genre: "3d-motion"
url: "https://huggingface.co/Jingong/VG3R"
model: "Jingong/VG3R"
license: "cc-by-nc-4.0"
downloads: 0
likes: 1
created: "2026-11-24"
updated: "2026-11-24"
flags: ["unverified"]
risk_notes: "重みはCC BY-NC 4.0で非商用の研究用途に限定。公式READMEはbfloat16対応GPUを要求し、論文の計測環境はNVIDIA GH200。長尺動画は37フレーム窓をstride 24で連結するため、READMEも窓間の誤差が長い動画で累積し得ると説明している。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131682979994845343"]
fetched_at: "2026-12-27T11:00:36Z"
---

# VG3R

## 出来ること

- 入力動画から各フレームの深度、カメラ姿勢、視野角を推定し、それらからシーンの点群を生成する。公式資料によると、Wan2.1の動画生成モデルを基盤にした前向き推定で、反復的なデノイズを使わない。

## 目的・背景

- 動画生成モデルが持つ時系列・幾何情報を、動画の深度とカメラをまとめて推定する3D再構成に利用する研究プロジェクト。ClipShiftは動画単位の逆深度シフトを補正し、LayerTapはDiTの複数層の特徴からフレームごとのカメラを推定する。深度には動画ごとに単一のスケール曖昧性が残る。

## 収録ファイル

- Hugging Faceのモデルカードでは `vg3r.safetensors`（float32、3.1 GB）を配布。これはVG3RのDiT LoRAと2つの推定ヘッドを含む追加重みで、実行にはWan2.1-T2V-1.3BのDiT・VAE重みとDVD v1.1の重みも必要。

## 実行条件

- 公式READMEはPython 3.11、CUDA版PyTorch 2.11.0、torchvision 0.26.0、およびbfloat16対応GPUを案内している。論文の結果はNVIDIA GH200で計測。重みの取得とセットアップには複数のモデル重みが必要。重みのライセンスはCC BY-NC 4.0で非商用の研究用途。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードの例では、GitHubリポジトリを導入し、VG3R・Wan2.1・DVDの重みを所定のローカルフォルダへ用意する。その後 `VG3R.from_pretrained("weights", "cuda")` でモデルを読み込み、`predict(model, read_frames("video.mp4"))` に動画フレームを渡すと、depth、カメラ姿勢 `c2w`、内部パラメータ `K`、pointsが返る。

## 変更履歴

- 2026-12-27: 初回登録
