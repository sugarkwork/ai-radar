---
name: "PhantomCtx"
genre: "other"
url: "https://github.com/r3xmax/PhantomCtx"
repo: "r3xmax/PhantomCtx"
license: "Apache-2.0"
stars: 484
language: "C"
created: "2026-06-16"
updated: "2026-06-17"
forks: 114
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 445
archived: false
flags: ["malicious", "unverified"]
risk_notes: "READMEに、署名済み実行ファイルを使ったActivation Context hijacking、リモートプロセスへのDLLロード、EDR監視ルールの回避を目的とする記述があります。 READMEはEDR回避を目的とするプロセスへのDLLロード手法を説明しています。Elastic等の検知回避に関する記述は作者の報告で、独立検証済みではありません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/shenxiankk/status/2130337860137988454"]
fetched_at: "2026-12-29T01:35:31.830374+00:00"
---

# PhantomCtx

## 出来ること

- READMEによると、Activation ContextのDLLリダイレクト情報を調べるrecon、ディスク上の実行ファイルを対象とするspawn、実行中プロセスを対象とするruntimeの各モードを備えます。作者は、Activation Contextのメモリ領域を同じアドレスに読み取り専用で再マップする手法を説明し、リモートメモリ書き込みに関するEDR監視の回避を意図すると述べています。効果は作者の説明であり、独立検証済みではありません。

## 目的・背景

- 作者は、従来のDLL hijacking/sideloadingと異なり脆弱な実行ファイルを必要としない手法として紹介しています。READMEでは、対象実行ファイルがIAT経由または絶対パスを指定しないLoadLibraryでDLLを解決することを条件として挙げています。用途の説明にはプロセスへのDLLロードとEDR回避が含まれます。

## 依存関係

- READMEに依存ライブラリの一覧はありません。コンパイルにはVisual Studioまたは互換コンパイラを推奨し、Visual Studioの場合はx64 Native Tools Command Prompt for VSからcompile.batを実行する手順を掲載しています。

## 実行条件

- READMEの例はWindows向けのx64実行ファイルです。Visual Studioのx64 Native Tools Command Prompt for VSを使うコンパイル例があります。対応Windowsバージョンなど、より細かな実行条件はREADME記載範囲では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のビルド手順は、x64 Native Tools Command Prompt for VSでリポジトリのルートへ移動し、compile.batを実行するものです。操作モードとしてrecon、spawn、runtimeが記載されています。攻撃・検知回避の具体的な実行コマンドはここでは掲載しません。

## 変更履歴

- 2026-12-29: 初回登録
