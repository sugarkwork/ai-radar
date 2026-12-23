---
name: "pi-promptimize"
genre: "prompt-design"
url: "https://github.com/dimitritholen/pi-promptimize"
flags: ["unverified"]
risk_notes: "READMEによると非公開リポジトリのため、Gitのアクセス権が必要。実用性・再現性は未確認（unverified）。モデル利用料金は未確認。"
repo: "dimitritholen/pi-promptimize"
stars: 14
forks: 2
open_issues: 1
size_kb: 57
language: "TypeScript"
created: "2026-11-06"
updated: "2026-12-01"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 7
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2122947972052771227"]
fetched_at: "2026-12-23T22:23:11.880798+00:00"
---

# pi-promptimize

## 出来ること

- Piの `/promptimize` で粗いプロンプトを入力し、Small・Medium・Largeから長さを選ぶ。判断に必要な情報が不足すると質問し、回答を踏まえてプロンプトを生成する。結果は編集、再生成、サイズ変更が可能。

## 目的・背景

- 曖昧な依頼から目的を整理し、確認可能な要件を含むプロンプトを作る拡張。READMEでは、原則として現在のディレクトリで動くコーディングエージェント向けに生成すると説明している。

## 依存関係

- Pi coding agentと、非公開リポジトリへアクセスできるGit環境が必要。READMEは認証方法としてGitHub CLIの認証・Git設定、またはSSH鍵を挙げている。

## 実行条件

- 生成にはセッションのモデルを既定で使用する。設定ファイル `~/.pi/agent/settings.json` または `.pi/settings.json` の `promptimize` でモデルと会話文脈の追加を設定できる。文脈追加は既定で無効。OS要件はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリへのGitアクセスを用意する。
2. `pi install git:github.com/dimitritholen/pi-promptimize` を実行する。
3. Piで `/promptimize` を開き、入力とサイズを指定する。
4. 質問が出たら回答し、結果を確認してEnterでエディターへ挿入する。

## 変更履歴

- 2026-12-23: 初回登録
