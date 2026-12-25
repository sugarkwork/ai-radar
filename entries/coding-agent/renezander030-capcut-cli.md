---
name: "capcut-cli"
genre: "coding-agent"
url: "https://github.com/renezander030/capcut-cli"
repo: "renezander030/capcut-cli"
license: "MIT"
stars: 1428
language: "JavaScript"
created: "2026-04-13"
updated: "2026-12-25"
forks: 183
open_issues: 3
commits_30d: 28
commit_cadence: "daily"
commits_90d: 76
size_kb: 17625
archived: false
flags: ["unverified"]
risk_notes: "READMEは古いバージョン（0.17.2以前）のfixture bundleに安定した端末識別子が含まれる可能性、0.17.0以前のコマンド／フィルター注入等の問題を記載し、修正済みバージョンを案内している。利用時は現行版を確認すること。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Manorgw/status/2136480838338371991"]
fetched_at: "2026-12-25T21:05:17.259369+00:00"
---

# capcut-cli

## 出来ること

- CapCut／剪映のローカル草稿を端末から作成・編集するCLIおよびJavaScriptライブラリ。READMEによると、動画と字幕を編集可能なトラックとして含む草稿を作成し、CapCutまたは剪映で開いて調整できる。READMEは字幕生成、翻訳、長尺カット、静音区間を考慮したカット機能も列挙している。書き出しはエディター上で利用者が行う。

## 目的・背景

- 動画編集の草稿をローカルで読み書きし、CLIやLLMエージェントから作業できるようにする独立プロジェクト。READMEでは、草稿データを直接扱い、サーバーやアップロードを使わない設計と説明している。例外として実験的な `caption --cloud` は文字起こし対象の音声をByteDanceへアップロードすると記載されている。

## 依存関係

- Node.js 18以上。READMEは組み込み機能のみでネイティブモジュール不要と記載。字幕機能にはWhisper、レンダリングにはFFmpeg、メディア情報の自動取得にはffprobe、翻訳には `ANTHROPIC_API_KEY` が任意で必要。

## 実行条件

- READMEにはnpm経由の導入に加え、Linux x64／arm64、macOS arm64／x64、Windows x64向けのポータブル配布手順がある。ポータブル版はNodeランタイムを同梱するが、FFmpegとWhisperは別途必要。Linux版はglibc向けでAlpine／muslを対象外としている。CapCut／剪映のローカル草稿を扱い、生成した草稿を対応するデスクトップエディターで開いて確認・調整する。

対応言語: READMEは英語、中国語、日本語のREADME版を提供している。CLIの利用者入力・出力として対応する自然言語の範囲は、提示された資料では機能別に明記されていない。（出典: https://github.com/renezander030/capcut-cli）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例: `npm install -g capcut-cli` で導入し、`capcut doctor` を実行。続けて `capcut quickstart my-first --video clip.mp4 --srt captions.srt` で草稿を作り、`capcut info ./my-first/ -H` で情報を確認する。生成した草稿をCapCutまたは剪映で開いて編集し、書き出す。

## 変更履歴

- 2026-12-25: 初回登録
