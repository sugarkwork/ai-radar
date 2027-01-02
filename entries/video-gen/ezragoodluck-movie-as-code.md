---
name: "movie-as-code"
genre: "video-gen"
url: "https://github.com/ezragoodluck/movie-as-code"
repo: "ezragoodluck/movie-as-code"
license: "MIT"
stars: 6
language: "Python"
created: "2026-12-06"
updated: "2026-12-06"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 25
archived: false
flags: ["unverified"]
risk_notes: "QAゲートによる一貫性確認や末尾フリーズ検出の実用上の効果は独立検証されていない。READMEはPython 3.11+を掲げる一方、環境構築や依存条件の詳細は記載が限られる。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/CY160909/status/2129960730652766305"]
fetched_at: "2027-01-02T09:09:41.639964+00:00"
---

# movie-as-code

## 出来ること

- READMEによると、storyboard.jsonでスタイル設定、ショット、音声を宣言し、スキーマ・連続性の検証、キーフレーム生成、コンタクトシート確認、動画生成、サンプル点でのQA、FFmpeg組み立てを行うAI短編制作パイプライン。xAI Grok Imagineをキーフレーム画像・画像編集・動画生成に、ComfyUIをローカルまたはSSHトンネル経由のGPU描画と音声ワークフローに利用する構成が記載されている。ローカルFFmpegによるトランジション、音量処理、SRT字幕焼き付けにも対応するとREADMEは説明している。

## 目的・背景

- READMEは、連続する短編制作でのキャラクターや衣装の不一致、問題のあるキーフレームへの動画生成クレジット消費、生成動画末尾の静止フレームを課題として挙げ、宣言的な設定、キーフレーム確認ゲート、フレームサンプリングを組み込む設計を説明している。これらの効果はREADMEの説明であり、独立した実用検証は確認していない。

## 依存関係

- READMEにある導入例は `pip install -e ".[dev]"`。Python 3.11+のバッジがある。ComfyUI、xAI API、FFmpegを利用する構成が記載されている。各依存の詳細なバージョンや全機能に必要な条件はREADMEから確認できない。

## 実行条件

- README記載のQuickstartは、サンプルstoryboardのvalidate、Grokのdry-run、ComfyUI用音声グラフ生成、キーフレーム承認ゲート、FFmpeg stitchのdry-runを案内している。Grokの実利用では `XAI_API_KEY` を環境変数に設定する例がある。ComfyUIのローカル実行またはSSHトンネル構成も説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartでは、`pip install -e ".[dev]"` の後、`movie-as-code validate examples/rainy_station_30s/storyboard.json` でサンプルを検証し、`movie-as-code render ... --engine grok --dry-run` で生成計画を確認する。続けて `audio-graph` でComfyUI音声グラフを作り、`approve-gate` でレビュー結果を登録、`stitch ... --dry-run` でFFmpeg組み立てコマンドを確認する手順が示されている。

## 変更履歴

- 2027-01-02: 初回登録
