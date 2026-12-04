---
name: "OpenShorts"
genre: "video-gen"
url: "https://github.com/mutonby/openshorts"
repo: "mutonby/openshorts"
stars: 10225
forks: 2183
open_issues: 43
size_kb: 102374
language: "Python"
created: "2025-12-19"
updated: "2026-12-03"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Y0urDumble/status/2120587202404962567"]
fetched_at: "2026-12-03T23:16:56.471308+00:00"
---

# OpenShorts

## 出来ること

- READMEによると、YouTubeリンクまたは動画ファイルから、場面選択、9:16への再構成、字幕、フック文、スコア、各プラットフォーム向けタイトルを含むクリップを生成する。クリップ編集、AIアクターを使うUGC動画生成、YouTube向けタイトル・サムネイル・説明文の作成機能も記載されている。機能説明は配布者の記述であり、独立した実機検証ではない。

## 目的・背景

- READMEはOpenShortsを、長尺動画からShorts、TikTok、Reels向けの短い動画を作るオープンソースのOpusClip代替として紹介している。セルフホスト版とホスト型Cloud版を案内している。

## 依存関係

- READMEはDockerによるセルフホストを案内し、Gemini、ElevenLabs、fal.aiなどのAPIキーを利用する機能を記載している。Geminiの代わりにOllama、LM Studio、vLLMなどのOpenAI互換サーバーを指定する選択肢も説明されている。機能ごとの詳細な依存関係はREADMEの説明を参照。

## 実行条件

- README記載のセルフホスト条件はDocker、8GB以上のRAM、モデルのダウンロード。CPUでの処理時間についても配布者の目安が記載されているが、環境による差を含む実測値としては確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従い、Dockerでセルフホスト環境を用意し、必要なモデルをダウンロードする。Geminiなどの機能を使う場合は対応するAPIキーを設定し、YouTubeリンクを貼るか動画ファイルをアップロードしてクリップ生成を開始する。

## 変更履歴

- 2026-12-04: 初回登録
