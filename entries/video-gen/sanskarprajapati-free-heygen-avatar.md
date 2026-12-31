---
name: "free-heygen-avatar"
genre: "video-gen"
url: "https://github.com/sanskarprajapati/free-heygen-avatar"
repo: "sanskarprajapati/free-heygen-avatar"
license: "MIT"
stars: 232
language: "Python"
created: "2026-12-25"
updated: "2026-12-25"
forks: 34
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 47
archived: false
flags: ["unverified"]
risk_notes: "READMEの性能値は作者がApple M4（16 GB）で計測した値で、独立検証ではない。CUDA、Linux、Windowsは未検証。README記載のライセンス確認時期は2026年12月だが、依存パッケージ等のライセンスは個別確認が必要。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/stretchcloud/status/2138237412879085855"]
fetched_at: "2026-12-31T08:24:36.220754+00:00"
---

# free-heygen-avatar

## 出来ること

- 自分のトーキングヘッド動画で人物ごとのモデルを学習し、音声ファイルから口の動きに合わせた動画を生成する。READMEでは、Whisper-tinyによる音声特徴量化、小型双方向LSTMによるフレームごとの口・顎形状予測、9.4百万パラメータのU-Netによる下顔面の再描画を説明している。出力は元映像に合成され、下顔面以外は元映像を維持する。

## 目的・背景

- READMEは、動画を自分のコンピューター上で処理し、サブスクリプションやアップロードなしでトーキングヘッドを生成する独立プロジェクトと説明している。HeyGenとは提携・承認・関係がなく、同社のコードやデータも含まないと明記。実在人物の映像は本人のもの、または明確な同意を得たものだけを使うよう案内している。

## 依存関係

- Python 3.11以降、ffmpeg 5.1以降。セットアップ時にWhisper-tiny、MediaPipe Face Landmarker、sd-vae-ft-mseの3モデルを取得する。Pythonパッケージとffmpegにはそれぞれ独自のライセンスがある。

## 実行条件

- README記載の実行確認環境はApple M4、メモリ16 GB、Apple GPUを使うPyTorch。CUDAは選択されるが未検証で、LinuxとWindowsも未検証。素材は合計約30分の正面向きトーキングヘッド映像が目安で、同じ見た目と明瞭な音声を推奨。1080p・25 fpsが最適とされ、HDR素材は事前にSDRへ書き出す。ディスク容量は約2 GBに加えて映像1分あたり約0.5 GB。作者計測では、32分・1080p・25 fpsの一人分素材で、レンダリング速度は25 fps出力時約17 fps、30 fps出力時約7.6 fps。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例: `git clone https://github.com/sanskarprajapati/free-heygen-avatar.git`、`cd free-heygen-avatar`、`python3 -m venv .venv`、`.venv/bin/pip install -e .`、`.venv/bin/talking-head all "/path/to/your/videos"`、`.venv/bin/talking-head render voice.wav -o output/video.mp4`。`all`はセットアップ、素材確認、素材準備、学習、テストを実行する。各段階は個別コマンドでも実行でき、停止地点から続行する。

## 変更履歴

- 2026-12-31: 初回登録
