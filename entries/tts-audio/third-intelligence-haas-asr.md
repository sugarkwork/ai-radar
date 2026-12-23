---
name: "Haas-ASR"
genre: "tts-audio"
url: "https://github.com/third-intelligence/Haas-ASR"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。投稿にある重みのApache 2.0適用範囲は添付READMEでは確認できない。"
repo: "third-intelligence/Haas-ASR"
stars: 73
forks: 5
open_issues: 0
size_kb: 8335
language: "Python"
created: "2026-10-22"
updated: "2026-12-21"
archived: false
license: "Apache-2.0"
commits_30d: 5
commits_90d: 12
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/tetumemo/status/2133891331412148413"]
fetched_at: "2026-12-23T11:44:03.448391+00:00"
---

# Haas-ASR

## 出来ること

- Haas-ja-v1.5で音声の一括・長時間・ライブ文字起こしを行う。逐語形式とフィラー等を除く意図重視形式を選択できる。話者登録によるFocus modeやカスタム語彙も提供される。機能はモデル版によって異なる。

## 目的・背景

- FastConformerとTDTデコーダーを用いる日本語音声認識モデルの推論コード。作者は日本語ベンチマークでCER strict 5.11%と報告している。独立実測は未確認。

## 依存関係

- Python 3.11以上、NeMo 2.7。任意のNemotron-3-Diarization連携にはPython 3.12が必要。

## 実行条件

- CUDA、Apple Silicon MPS、CPUに対応。任意のオンデバイス実行にはCore ML（macOS 15以上／iOS 18以上）、GGUF（CMake 3.18以上、C++17）、またはONNX Runtimeを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: Haas-ja-v1.5の音声認識対象は日本語。（出典: https://github.com/third-intelligence/Haas-ASR）

## 最短手順

- README記載手順。
```bash
git clone https://github.com/third-intelligence/Haas-ASR.git
cd Haas-ASR
uv sync
uv run python examples/quickstart.py --model third-intelligence/Haas-ja-v1.5 example.wav
```
音声ファイルを用意して実行する。

## 変更履歴

- 2026-12-23: 初回登録
