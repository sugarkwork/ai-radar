---
name: "Shader Skills"
genre: "coding-agent"
url: "https://github.com/gokayfem/shader-skills"
repo: "gokayfem/shader-skills"
license: "MIT"
stars: 497
language: "Rust"
created: "2026-06-20"
updated: "2026-11-20"
forks: 38
open_issues: 0
commits_30d: 24
commit_cadence: "daily"
commits_90d: 36
size_kb: 41483
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/Y0urDumble/status/2119456820758524021"]
fetched_at: "2026-11-22T13:32:40.234718+00:00"
---

# Shader Skills

> 出典の確認日時: 2026-11-22 13:32 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- AIコーディングエージェントによるGLSLの作成、デバッグ、最適化を支援する。READMEによれば、21モジュールに197種類のGLSL関数名を収録し、依存関係を解決して単一ファイルにまとめるバンドラーとチェッカーを備える。リポジトリにはインタラクティブなシェーダー例とWebGPUの作例も含まれる。

## 目的・背景

- READMEは、エージェントが数式を誤って想起したり視覚確認を省いたりすること、デスクトップGLSLでは通るコードがWebGLで拒否されることを課題として挙げる。GPU上でのSDFやノイズ等の検査、バンドラー、WebGL向けチェッカーで作成を支援すると説明している。

## 依存関係

- READMEにはインストーラーとして `npx skills add gokayfem/shader-skills` が記載されている。個別の依存関係は、提示されたREADME抜粋からは確認できない。

## 実行条件

- READMEによれば、オフラインのシェーダービューアーはローカルチェックアウトから開くかHTMLを取得して、WebGL2対応ブラウザーで実行できる。利用可能なエージェントとしてClaude Code、Codex、Cursor、GitHub Copilot、Gemini CLIを列挙している。

対応言語: 自然言語の対応範囲はREADME抜粋で確認できない。記載されたGLSL、Shadertoy、WebGL2は技術・実行環境であり、利用者が入力・出力に使える自然言語の証拠ではない。（出典: https://github.com/gokayfem/shader-skills）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npx skills add gokayfem/shader-skills` を実行し、インストーラーで `shader-art-coding` と利用するコーディングエージェントを選ぶ。READMEの例では、Shadertoyシェーダーを作成し、単一ファイルにバンドルしてチェックするよう依頼している。

## 変更履歴

- 2026-12-05: 初回登録
