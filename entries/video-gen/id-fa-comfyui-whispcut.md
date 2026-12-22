---
name: "ComfyUI-WhispCut"
genre: "video-gen"
url: "https://github.com/id-fa/ComfyUI-WhispCut"
flags: ["unverified"]
risk_notes: "READMEによると、1080pのIMAGE出力は1フレーム約25MBで、長い動画では大量のメモリを消費する。ブラウザ非対応のコンテナでは音声付きプレビューが利用できない。"
repo: "id-fa/ComfyUI-WhispCut"
stars: 0
forks: 1
open_issues: 0
size_kb: 188
language: "Python"
created: "2026-12-18"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/aiaicreate/status/2134102437527171317"]
fetched_at: "2026-12-22T14:59:26.623787+00:00"
---

# ComfyUI-WhispCut

## 出来ること

- Whisperと単語単位の強制アライメントで動画を文字起こしし、文字起こしから選択した単語を残す・削除する・復元する操作ができる。カット位置は無音付近への自動調整やフレーム単位の微調整に対応。カット部分を飛ばす音声付きプレビュー、字幕の修正・焼き込み、VIDEO・IMAGE・AUDIO・SRTテキストの出力を提供すると作者は説明している。

## 目的・背景

- 文字起こしを使って動画の不要部分を選び、残すフレーム範囲として編集するためのノード。WhisperX方式の処理を採用し、句読点の扱いと語尾のタイムスタンプをカット用途向けに調整しているとREADMEに記載されている。

## 依存関係

- 追加の必須依存はfaster-whisper。READMEではPyTorch、transformers、PyAV、PillowはComfyUIに付属すると説明している。whisperxパッケージへの依存を避け、同プロジェクトのアライメントコードを移植している。MITライセンスで、移植部分はBSD-2-Clause。

## 実行条件

- ComfyUI環境が必要。アライメントはPyTorchを使用し、WhisperのGPU実行にはCTranslate2用のCUDA 12ランタイムライブラリが必要。READMEによると不足時はCPUへフォールバックする。必要に応じて nvidia-cublas-cu12 と nvidia-cudnn-cu12 を追加する。初回文字起こし時にモデルをダウンロードする。残すフレーム範囲が空きメモリに収まらない場合は実行前にエラーとなる。

対応言語: アライメントモデルのある言語として日本語、英語、中国語、ドイツ語、フランス語、スペイン語、イタリア語、韓国語、ポルトガル語、ロシア語、オランダ語などを列挙。（出典: https://github.com/id-fa/ComfyUI-WhispCut）
日本語対応: 日本語の文字起こしとアライメントを説明。日本語では1文字単位のタイムスタンプを付与する。（出典: https://github.com/id-fa/ComfyUI-WhispCut）

## 最短手順

- 1. ComfyUI-ManagerでWhispCutを検索してInstallし、ComfyUIを再起動する。手動の場合はComfyUI/custom_nodes/に配置し、requirements.txtをインストールする。
2. WhispCutノードで動画とmodel、languageを選び、Transcribeを押す。
3. 単語を選択し、Keep only、Delete、Restoreで編集する。
4. タイムラインで範囲を調整し、Spaceでプレビューする。
5. Queueで実行し、video、images、audio、srtを取得する。

## 変更履歴

- 2026-12-22: 初回登録
