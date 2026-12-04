---
name: "RNNoise"
genre: "other"
url: "https://github.com/xiph/rnnoise"
repo: "xiph/rnnoise"
license: "BSD-3-Clause"
stars: 5988
language: "C"
created: "2017-08-03"
updated: "2025-02-22"
forks: 1094
open_issues: 208
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 910
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/flxrnc/status/2120237588594217105"]
fetched_at: "2026-11-30T07:44:33.024831+00:00"
---

# RNNoise

## 出来ること

- READMEによると、RNNoiseは再帰型ニューラルネットワークに基づくノイズ抑制ライブラリです。例として、RAW形式の16-bit PCM、48 kHz、モノラル音声を処理するコマンドラインツールが付属します。

## 目的・背景

- READMEは、アルゴリズムの説明資料としてJ.-M. Valinの論文「A Hybrid DSP/Deep Learning Approach to Real-Time Full-Band Speech Enhancement」を案内しています。README記載の説明では、結果は学習データの組み合わせ、学習時間、乱数シードなどに依存します。

## 依存関係

- ビルドにはautogen.sh、configure、makeを使います。READMEによると、autogen.shがXiph.Orgサーバーからモデルファイルをダウンロードします。学習にはPython 3を使い、音声・ノイズデータは48 kHz、16-bit PCM（machine endian）が必要です。

## 実行条件

- 付属デモはRAW形式の16-bit（machine endian）、48 kHz、モノラルPCMを入力し、RAW形式の16-bit PCMを出力します。WAV形式ではありません。READMEは、AVX2対応アーキテクチャをCFLAGSの-marchで指定するか、configureに--enable-x86-rtcdを渡す方法を推奨しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のビルド手順は、リポジトリで ./autogen.sh、./configure、make を実行します。デモは ./examples/rnnoise_demo <noisy speech> <output denoised> で実行します。

## 変更履歴

- 2026-12-04: 初回登録
