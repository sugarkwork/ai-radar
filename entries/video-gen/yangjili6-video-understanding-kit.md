---
name: "Video Understanding Kit"
genre: "video-gen"
url: "https://github.com/yangjili6/video-understanding-kit"
repo: "yangjili6/video-understanding-kit"
flags: ["unverified"]
risk_notes: "採取フレームやショット境界、重複除去はナビゲーションと表示量の削減を目的とし、動画内容の網羅を保証しない。硬字幕のテキスト化は自動では行われず、画像帯にも誤検出・見落としの可能性がある。"
stars: 4
forks: 0
open_issues: 0
size_kb: 3156
language: "JavaScript"
created: "2026-10-19"
updated: "2026-11-17"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/superfang119/status/2120157314867147180"]
fetched_at: "2026-11-29T14:17:55.410062+00:00"
---

# Video Understanding Kit

## 出来ること

- 動画を時間情報付きフレーム、ショット時間線、最大6フレームのグリッド、字幕領域の画像帯として整理し、index.jsonやpages.jsonとともに出力する。任意で内蔵ソフト字幕を抽出し、ローカル音声認識を実行できる。硬字幕はOCRせず画像帯として出力する。

## 目的・背景

- 動画を閲覧・再確認しやすい視覚資料に整理するツール。サンプリングや重複除去はナビゲーションと減量のためのもので、元動画に情報がないことの証明にはならない。重要な画面・数字・台詞は元フレームまたは元音声で確認する。

## 依存関係

- README記載の実行要件はNode.js 20以降、pnpm、FFmpeg、ImageMagick。TransNetV2と、ASR使用時のsherpa-onnx Paraformerを利用する。モデル重みはリポジトリに同梱されず、READMEは各プロジェクトのライセンス確認を案内している。

## 実行条件

- ASRは--asr指定時にローカルで実行し、ソフト字幕抽出は--subs指定時に互換性のある内蔵字幕トラックがある場合に行う。字幕トラックがない場合、硬字幕をOCRに変換しない。サンプリング予算はDSH_FRAME_BUDGET、期待する最大隣接間隔はDSH_MAX_GAP_SECで設定できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- pnpm install
pnpm run models
node pipeline.mjs --video video.mp4 --out out

ソフト字幕抽出は--subs、音声認識は--asrを追加する。

## 変更履歴

- 2026-12-04: 初回登録
