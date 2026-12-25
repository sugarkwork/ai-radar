---
name: "PocketKV"
genre: "model-serving"
url: "https://github.com/karankulshrestha/Pocketkv"
flags: ["unverified"]
risk_notes: "研究プレビュー。検証済みモデルはQwen2.5-1.5B-Instructのみで、他のfull-attention Qwen2チェックポイントは実験的対応。性能値は作者の測定結果。"
repo: "karankulshrestha/Pocketkv"
stars: 11
forks: 0
open_issues: 1
size_kb: 1414
language: "Python"
created: "2026-12-16"
updated: "2026-12-17"
archived: false
license: "Apache-2.0"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/crazyMLguy/status/2133645538323243443"]
fetched_at: "2026-12-25T01:47:55.352669+00:00"
---

# PocketKV

## 出来ること

- モデル重みをGPUに保持し、古いKVキャッシュブロックをSSDへ移す。CLIとPython APIで生成・会話を実行できる。CPU上でGPU・RAM・SSDのキャッシュ動作をシミュレーションできる。作者は約32Kトークンの試験でKV用VRAMが896 MiBから262 MiBになったと報告している。速度は低下する。適応的ブロック選択は必要箇所を見落とす場合があり、全履歴で候補トークンを検証する --verify も用意されている。

## 目的・背景

- 長い入力で増大するKVキャッシュのGPUメモリ使用量を抑える。キャッシュ全体がGPUに収まる場合、作者はGPUに保持することを推奨している。

## 依存関係

- Python 3.11以上。推論にはCUDA対応NVIDIA GPU、ネイティブBF16対応、SSDが必要。モデル重みはVRAMに収まる必要がある。CPUシミュレーターはPythonとNumPyを使用。Linux・WSL2の任意のio_uringバックエンドにはg++、Pythonヘッダー、liburing-devが必要。

## 実行条件

- WindowsではMSVC x64 C++ビルドツールとWindows SDKが必要。Linux・WSL2では既定でPythonワーカーを使用し、O_DIRECT対応のローカルファイルシステムを選ぶ。WSL2ではLinuxホームディレクトリにキャッシュを置く。作者の導入例はPython 3.12とPyTorch CUDA 12.8。初回生成時に約3 GBのモデル重みを取得する。キャッシュにはプロンプト由来のデータが含まれるため非公開で扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ直下で新しいPython環境を有効化し、READMEの例に従って実行する。
```sh
python -m pip install torch==2.11.0+cu128 --index-url https://download.pytorch.org/whl/cu128
python -m pip install -c constraints.txt .
pocketkv doctor
pocketkv generate --prompt "Why is the sky blue?" --max-new-tokens 32
```
GPUやドライバーに応じてPyTorchのCUDAビルドを調整する。CLIが見つからなければ python -m pocketkv doctor を使用する。

## 変更履歴

- 2026-12-25: 初回登録
