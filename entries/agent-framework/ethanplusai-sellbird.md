---
name: "Sellbird"
genre: "agent-framework"
url: "https://github.com/ethanplusai/sellbird"
repo: "ethanplusai/sellbird"
license: "AGPL-3.0"
stars: 12225
language: "Python"
created: "2026-03-12"
updated: "2026-12-21"
forks: 2424
open_issues: 192
commits_30d: 36
commit_cadence: "daily"
commits_90d: 100
size_kb: 25680
archived: false
flags: ["unverified"]
risk_notes: "提供されたREADME本文はQuick startの途中で終わっているため、インストールや初期設定の全手順は確認できていない。機能・料金に関する記述はREADMEの説明であり、独立検証はしていない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2134063912513425629"]
fetched_at: "2026-12-23T03:18:40.101232+00:00"
---

# Sellbird

## 出来ること

- 公式READMEの説明では、企業の探索、企業サイト上の購買シグナル確認、意思決定者の探索、メールアドレスの確認、個別メールの作成・送信、返信対応を行うアウトリーチ用パイプライン。確認後に止めて、sellbird exportでCSVを書き出す使い方も説明されている。Claude Code、Claude desktop、Codexから状態確認などを行う連携も紹介されている。これらはREADME記載の機能説明で、独立した動作確認ではない。

## 目的・背景

- 手作業のコールドメールを減らし、見込み企業の発見から返信対応までを自分の環境で進めるためのオープンソース・アウトリーチ基盤として説明されている。READMEでは、送信などの承認は利用者がアプリ上で行う設計としている。

## 依存関係

- README記載の前提はPython 3.11以降、Claude ProまたはMaxとログイン済みClaude CLI、あるいはCodex CLIを利用できるChatGPTプラン。送信にはメールボックスが必要で、Gmail、Microsoft 365、SMTPに対応すると説明されている。

## 実行条件

- READMEではローカルマシンで動作すると説明されている。ClaudeまたはCodexを介して推論し、APIキーやトークンごとのAPI課金は不要と記載。企業探索は既定の無料ソースまたは有料ソースを選択できるとしている。対応OSの詳細は提供されたREADME本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEで確認できた範囲では、Python 3.11以降を用意し、Claude CLIを使う場合はClaude ProまたはMaxで `claude login` を実行する。Codexを使う場合はCodex CLIを利用できるChatGPTプランが必要。送信元のメールボックスも用意する。READMEには `sellbird connect` を一度実行するかダッシュボードのConnectを押してエージェントに接続する手順もある。Quick startの続きが提供本文に含まれないため、インストールを含む全手順は確認できていない。

## 変更履歴

- 2026-12-23: 初回登録
