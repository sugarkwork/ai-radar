---
name: "TurnstileSolver (CaptchaSolver)"
genre: "other"
url: "https://github.com/User00092/TurnstileSolver"
repo: "User00092/TurnstileSolver"
license: "unknown"
stars: 2
language: "Python"
created: "2026-05-06"
updated: "2026-05-06"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 20
archived: false
flags: ["unverified"]
risk_notes: "READMEにあるCloudflare challengeの回避挙動や、非headless ChromeとXvfbが実表示環境と区別できないという説明は作者の主張で、独立確認されていません。ライセンスはGitHub API上で不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/awe0_io/status/2130231600172642335"]
fetched_at: "2027-01-02T05:47:47.121171+00:00"
---

# TurnstileSolver (CaptchaSolver)

## 出来ること

- READMEは、FlareSolverr互換の`POST /v1` API、Cloudflare challengeとTurnstile widgetの処理、HTML・Cookie・Turnstile tokenの返却、ブラウザーセッションの再利用を説明しています。これらはREADMEに記載された機能で、独立した動作確認はありません。

## 目的・背景

- READMEはFlareSolverrのdrop-in replacementとして説明し、既存連携で同じ`POST /v1`インターフェースを使う想定を示しています。

## 依存関係

- README記載: Python 3.12以上、ChromeまたはChromium。Docker利用時はXvfbを使う構成です。

## 実行条件

- README記載のローカル手順は`pip install -r requirements.txt`の後に`python main.py`を実行します。Dockerは`docker compose up -d`で起動し、サービスのポートは8191です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Dockerでは`docker compose up -d`。ローカルではPython 3.12以上とChrome/Chromiumを用意し、`pip install -r requirements.txt`、`python main.py`の順に実行します。APIは`POST /v1`へJSONを送り、例として`cmd`に`request.get`、`url`に対象URLを指定します。

## 変更履歴

- 2027-01-02: 初回登録
