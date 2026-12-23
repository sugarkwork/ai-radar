---
name: "nanolize"
genre: "coding-agent"
url: "https://github.com/NVlabs/nanolize"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "投稿の23組の比較結果はREADMEにも著者側の集計として掲載されている。コード51.4%減、セッショントークン68.7%減、費用53.2%減は個別の生成性能を保証しない。クリスマスの映画制作Agentシステム公開予定は添付READMEでは確認できない。"
repo: "NVlabs/nanolize"
stars: 1914
forks: 128
open_issues: 36
size_kb: 97294
language: "Python"
created: "2026-12-04"
archived: false
license: "Apache-2.0"
commits_30d: 76
commits_90d: 76
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/JamesDa55049936/status/2135571109789778247"]
fetched_at: "2026-12-23T12:05:09.924166+00:00"
---

# nanolize

## 出来ること

- nano-code2videoはコード生成エージェント向けの動画制作スキル。GLSL、Three.js、Blender、C++を対象とする。既存リポジトリにはproduct=videoでレンダーが読むファイルを追跡し、元の映像・音声との照合を伴うコード縮小を指示できるとREADMEは説明している。

## 目的・背景

- エージェントが生成するコードを簡潔に保ち、既存コードを選択した動作を維持しながら縮小する。READMEの動画比較はnano-skillの有無を比較した23組の著者報告。

## 依存関係

- nanolize CLIはPython 3.11以上とGitを要求する。LinuxではClaude Code／Geminiランナーおよびproduct=videoのレンダーにbwrapが必要とREADMEに記載されている。nano-code2videoのreferencesとassetsはスキル内に保持する。

## 実行条件

- スキルの配置先はCodexでは~/.codex/skills/、Claudeでは~/.claude/skills/、Cursorでは~/.cursor/skills/。既存リポジトリの書き換えにはクリーンなGitチェックアウトを指定する。READMEでは作業先をnanolize-runs/<repository>/としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. git clone --depth 1 https://github.com/NVlabs/nanolize.git で取得する。
2. nano-skill/nano-code2video/をreferencesとassetsを含めて~/.codex/skills/へコピーする。
3. Codexで動画制作を依頼する。
既存の動画リポジトリを縮小する場合は、READMEの手順に従いcodex plugin marketplace add https://github.com/NVlabs/nanolize.git と codex plugin add nanolize@nanolize を実行し、$nanolize path/to/repo product=video を指定する。

## 変更履歴

- 2026-12-23: 初回登録
