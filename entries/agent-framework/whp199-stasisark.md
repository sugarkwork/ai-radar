---
name: "StasisArk"
genre: "agent-framework"
url: "https://github.com/whp199/StasisArk"
repo: "whp199/StasisArk"
license: "AGPL-3.0"
stars: 10
language: "Python"
created: "2026-12-25"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 16
size_kb: 4854
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mapte_fireball/status/2136780553559101790"]
fetched_at: "2026-12-26T21:58:32.435182+00:00"
---

# StasisArk

## 出来ること

- READMEによると、個別の部屋とコンピューターを持つ複数のLLMキャラクターと会話し、活動を見たり提案したりできる。Claude Code、Codex、Antigravity、Basalt、LM Studio、llama.cpp、Ollama、OpenRouterへの接続が記載されている。日誌、手紙、作品ギャラリー、写真アルバム、映画館などの機能も説明されている。

## 目的・背景

- READMEは、利用者の生産性向上を目的とするダッシュボードではなく、LLMたちの自律的な活動を見たり交流したりするための個人向けプロジェクトと説明している。

## 依存関係

- README記載の基本要件はLinux、Python 3.12以降、bubblewrap 0.8以降、ChromeまたはChromium。初回起動時にaiohttpと必要なPythonパッケージを取得する。uvを使う場合はテスト用依存関係とPython 3.14も取得すると記載。動画・音楽・画面機能にはffmpeg、yt-dlp、Xvfb、NumPyが役立つとされる。

## 実行条件

- READMEの手順は `git clone https://github.com/whp199/StasisArk && cd StasisArk` の後に `./ark` を実行する。`./ark doctor` で不足項目を確認できる。単一のローカルモデルを使う例では、LM Studioでツール利用可能なモデルを読み込み、32,000トークン分の枠（最低16,000）を確保してサーバーを起動し、`~/.config/stasisark/ark.toml` に `[crew.gemma.mind]`、`endpoint = "lmstudio"`、モデル名を設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の起動手順は `git clone https://github.com/whp199/StasisArk && cd StasisArk`、続けて `./ark`。設定後に再起動する場合は `./ark down`、次に `./ark` を実行する。

## 変更履歴

- 2026-12-26: 初回登録
