---
name: "BaoCut"
genre: "video-gen"
url: "https://github.com/JimLiu/baocut"
repo: "JimLiu/baocut"
flags: ["unverified"]
risk_notes: "取得済みREADMEは途中までのため、リポジトリ全体のライセンス条件は不明。YuE2は非商用利用限定とREADMEに記載されている。 GitHub APIでライセンスを確認できていません。"
stars: 2012
forks: 215
open_issues: 2
size_kb: 333460
language: "TypeScript"
created: "2026-07-13"
updated: "2026-12-21"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RoundtableSpace/status/2134012070253461679"]
fetched_at: "2026-12-23T10:27:38.194776+00:00"
---

# BaoCut

## 出来ること

- READMEによると、動画の文字起こし、字幕、翻訳・吹き替え、無音や言い直しのカット、縦型ショート作成、プロンプトからの動画制作に対応する。編集結果はタイムラインで確認・修正できる。MP4、字幕、音声などを書き出せる。

## 目的・背景

- CLI、MCP、デスクトップアプリから同じ動画を編集する構成。READMEでは、エージェントの編集と人間による確認を同じタイムラインで行う設計を説明している。

## 依存関係

- 機能に応じてローカルモデルまたはオンラインAPIを使用する。文字起こしにはWhisperやQwen3-ASRなど、音声分離にはHTDemucsを挙げている。外部エージェントとしてClaude CodeやCodex CLIを利用できる。

## 実行条件

- READMEの配布案内はmacOS（Apple Silicon）とWindows。初回起動でCLIを配置し、baocut statusで利用可能な機能と不足するモデルやffmpegなどを確認する。音楽生成モデルは別途取得する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. BaoCutをインストールして一度起動する。
2. `baocut status` で状態を確認する。
3. `baocut skill install` でエージェント用スキルを配置する。MCP接続には `baocut mcp install` を使う。
4. エージェントに動画の文字起こしや字幕追加を依頼する。
5. レビューリンクでタイムラインを確認し、修正後に書き出す。

## 変更履歴

- 2026-12-23: 初回登録
