---
name: "WorldBind-Fast"
genre: "video-gen"
url: "https://huggingface.co/TencentARC/WorldBind-Fast"
model: "TencentARC/WorldBind-Fast"
license: "apache-2.0"
downloads: 104
likes: 3
created: "2026-12-28"
updated: "2026-12-31"
flags: ["unverified"]
risk_notes: "カードの上部には一般的なDiffusers.from_pretrained例が掲載されていますが、同カードの注記および公式READMEは専用WorldBindリポジトリのscripts.inference.run_worldbindで読み込むよう指定し、単独のDiffusersパイプラインではないとしています。実行にはLinux、BF16対応NVIDIA GPU、Python 3.12、uv、ffmpeg/ffprobeが必要とREADMEに記載。カードは本体をApache-2.0としつつ、repencoder初期化重みはFAIR Noncommercial Research License対象と記載しています。ローカル実行の独立検証は未実施です。"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ahab_developer/status/2138861470888923434"]
fetched_at: "2027-01-01T09:12:00Z"
---

# WorldBind-Fast

## 出来ること

- 公式カードによると、カメラ制御動画を生成し、2D上の表面対応と複数視点から整合する光線を使ってsurf​​el形状を更新、過去キーフレームのテクスチャを対応付ける3Dメモリを備えます。著者はこれにより長い軌跡や再訪時のドリフトを抑え、細部を保持すると説明しています。これは著者の機能説明であり、独立した実機評価ではありません。

## 目的・背景

- カメラが同じ場所へ戻る長時間の動画生成で、過去に見た表面や外観を参照して視点間の一貫性を保つことを目的とする研究用モデル。WorldBind-FastはWorldBindの少ステップDMD蒸留版です。

## 収録ファイル

- モデルカードには、事前統合済みtransformer、adapter（蒸留Identity-DMD LoRA、UCPEカメラadapter、timestep設定）、Helios共有コンポーネント（model_index、scheduler、tokenizer、text_encoder、VAE）、学習用初期化重み（repencoder、ucpe_init）、SHA256SUMSが記載されています。

## 実行条件

- 公式WorldBind README記載: Linux、BF16対応NVIDIA GPU、Python 3.12、uv、ffmpeg/ffprobe。CUDA 12.8向けPyTorch 2.10.0系を案内し、推論時の幾何メモリ準備には固定リビジョンのDepth Anything 3とUFM-G、およびそれらの重みが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- WorldBindリポジトリの環境を準備し、Hugging Face CLIでTencentARC/WorldBind-Fast、Depth Anything 3、UFMの重みを取得します。公式READMEの例ではexamples/orbia_case_0001を使い、python -m scripts.inference.run_worldbindに--model fast、fast.yaml、モデル・transformer・adapterのパス、--da3、--ufmg、--max-chunks 2を渡して65フレームのプレビューを生成します。--check-onlyでモデル読み込み確認も可能です。

## 変更履歴

- 2027-01-01: 初回登録
