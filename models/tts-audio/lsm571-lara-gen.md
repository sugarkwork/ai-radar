---
name: "LARA-Gen"
genre: "tts-audio"
url: "https://huggingface.co/LSM571/LARA-Gen"
model: "LSM571/LARA-Gen"
license: "cc-by-nc-4.0"
downloads: 0
likes: 0
created: "2026-11-08"
updated: "2026-11-08"
flags: ["unverified"]
risk_notes: "実機での生成・再現性は未確認。モデルカードは本体重み2ファイルに加えてT5-baseとEnCodecの固定版依存物を初回に取得すると説明している。投稿では「instrumental」としているが、モデルカードの生成手順は楽器のみの出力を保証する条件を示していない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Machinedelusion/status/2119997726129828269"]
fetched_at: "2026-12-15T08:35:08Z"
---

# LARA-Gen

## 出来ること

- モデルカードは、arousal（覚醒度）とvalence（感情価）を1〜9の連続値で指定して音楽を生成するモデルとして説明している。入力値は(arousal, valence)の順で、(x-5)/4により正規化される。カード記載の実行例はarousal 7.4、valence 5.8。著者らの論文も連続valence–arousal条件による音楽生成を説明する。

## 目的・背景

- 投稿者は、文章によるムード指定の代わりにarousalとvalenceの2値を調整する方式で、MusicGenを感情モデルに合わせてファインチューニングしたものと説明している。モデルカードはMusicGen-mediumをベースモデルとして記載。論文は潜在表現のアラインメントによる連続感情制御を提案している。性能や生成音楽の品質に関する評価は著者らの報告であり、独立検証ではない。

## 収録ファイル

- モデルカードによると、model.safetensorsとav_encoder.safetensorsの両方が最終論文のメインチェックポイントに必要。カードには対応するlaragen/コードも含まれるとある。モデル重みはCC BY-NC 4.0、コードはMITと記載され、外部のT5とEnCodecにはそれぞれのライセンスが適用される。

## 実行条件

- モデルカード記載: Python 3.9または3.10、システムのパッケージ管理経由でFFmpegを導入し、requirements.txtの依存関係をインストールする。PyTorchとtorchaudioは環境に合うwheelを揃える。CUDAを推奨し、--device cpuも利用可能だが低速と説明。初回ロードでは固定リビジョンのt5-baseとfacebook/encodec_32khzを取得する。カードの実行検証報告はPyTorch 2.1.1、CPUのattention/streamingチェック、CUDA FP16のstreamingチェック、NVIDIA A100での30秒生成。これはカード作成者の報告で、こちらでの再実行ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの手順: モデルのファイル一式を利用するディレクトリに用意し、そこから `python -m pip install -r requirements.txt` を実行する。続けて `python generate.py --arousal 7.4 --valence 5.8 --seed 204000 --output outputs/example.wav` を実行する。生成例は30秒、32 kHz、モノラルで、音量正規化される。`--duration` は0.5〜30秒。Python APIでは `from laragen import LaraGen; model = LaraGen('.', device='cuda'); audio = model.generate(arousal=7.4, valence=5.8, seed=204000)` とする。

## 変更履歴

- 2026-12-15: 初回登録
