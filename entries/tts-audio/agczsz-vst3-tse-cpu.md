---
name: "VST3-TSE-CPU"
genre: "tts-audio"
url: "https://github.com/agczsz/VST3-TSE-CPU"
repo: "agczsz/VST3-TSE-CPU"
flags: ["unverified"]
risk_notes: "学習済み重み、ONNXモデル、DLL、コンパイル済みプラグインは同梱されない。抑制性能はデータと重みに依存し、特定の抑制量は保証されない。"
stars: 0
forks: 0
open_issues: 0
size_kb: 195
language: "Python"
created: "2026-12-23"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/fanfankp/status/2135738065385578501"]
fetched_at: "2026-12-23T22:27:45.853781+00:00"
---

# VST3-TSE-CPU

## 出来ること

- 作者によると、Stream TSE Burst / Channel はマイク入力から指定話者を抽出する Windows x64 CPU 向け VST3 の構成を提供する。Wet、Output、Bypass を操作できる。

## 目的・背景

- 固定話者の干声音声を対象とする。因果 STFT と複素時周波数マスクを利用する構成。作者記載の参考設定は 48 kHz、最大ブロック長 256 サンプルで、報告遅延は Burst 約179 ms、Channel 約107 ms。音声機器やホスト等の遅延は含まない。

## 依存関係

- 構築には Python 3.11、requirements.txt の依存関係、Zig 0.14.x、Windows x64 用 ONNX Runtime 1.23.2 の DLL、互換チェックポイントまたは事前エクスポート済み ONNX が必要。MP3/M4A/AAC の清掃には FFmpeg が必要。

## 実行条件

- Windows x64 の VST3 対応ホストを使用する。作者は干声・単一固定話者を想定し、残響や環境雑音への性能を保証していない。学習データと重みの利用許諾は個別に確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 互換チェックポイント burst_best.pt と channel_best.pt を checkpoints/ に準備し、PowerShell で `python vst3/build.py --checkpoint-dir checkpoints --onnxruntime C:\tools\onnxruntime-1.23.2 --zig C:\tools\zig\zig.exe --output "vst3\dist\Stream TSE"` を実行する。事前 ONNX を使う場合は burst_cpu.onnx と channel_cpu.onnx を vst3/build/onnx/ に配置し --onnx-dir を指定する。生成した Stream TSE フォルダー全体を C:\Program Files\Common Files\VST3\ にコピーし、ホストのマイクトラックに Burst または Channel の一方を挿入する。

## 変更履歴

- 2026-12-23: 初回登録
