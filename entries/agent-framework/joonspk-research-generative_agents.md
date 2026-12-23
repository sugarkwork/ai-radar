---
name: "Generative Agents"
genre: "agent-framework"
url: "https://github.com/joonspk-research/generative_agents"
repo: "joonspk-research/generative_agents"
stars: 22497
forks: 3143
open_issues: 148
size_kb: 48341
language: "unknown"
created: "2023-07-23"
updated: "2024-08-05"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Maxdkhye/status/2133915205113700853"]
fetched_at: "2026-12-23T11:08:05.486932+00:00"
---

# Generative Agents

## 出来ること

- 著者らの生成エージェントと仮想環境を使い、Smallville上でシミュレーションを実行・保存・再生できるとREADMEは説明する。25体と3体の初期シミュレーションが付属する。ゲームへの統合効果は確認していない。

## 目的・背景

- 論文『Generative Agents: Interactive Simulacra of Human Behavior』に付随する研究用リポジトリ。人間らしい行動を模擬するエージェントとゲーム環境を提供する。

## 依存関係

- requirements.txt記載のパッケージとOpenAI APIキーが必要。仮想環境を推奨。

## 実行条件

- 著者のテスト環境はPython 3.9.12。Django環境サーバーとエージェントシミュレーションサーバーを同時に起動する。ChromeまたはSafariを推奨。READMEではAPIのレート制限時の停止や費用の可能性を報告している。現行APIとの互換性と料金は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. reverie/backend_server/utils.pyをREADMEの例に従って作成し、APIキーと名前を設定する。
2. requirements.txtの依存関係をインストールする。
3. environment/frontend_serverで `python manage.py runserver` を起動し、維持する。
4. 別の端末でreverie/backend_serverに移動し、`python reverie.py` を実行する。
5. 初期名に `base_the_ville_isabella_maria_klaus`、新規名に任意の名前を入力する。
6. `run 100` で100ステップ進める。`fin` で保存して終了、`exit` で保存せず終了する。

## 変更履歴

- 2026-12-23: 初回登録
