---
name: "Botasaurus"
genre: "coding-agent"
url: "https://github.com/omkarcloud/botasaurus"
repo: "omkarcloud/botasaurus"
license: "MIT"
stars: 5911
language: "TypeScript"
created: "2023-05-09"
updated: "2026-12-21"
forks: 512
open_issues: 59
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 14
size_kb: 91851
archived: false
flags: ["unverified"]
risk_notes: "ボット検出回避やアクセス成功に関するREADMEの効果主張は作者の記述であり、独立検証されていない。サイトや環境による実用性・再現性も未確認。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2136005204013175209"]
fetched_at: "2026-12-24T17:20:15.000531+00:00"
---

# Botasaurus

## 出来ること

- READMEでは、ブラウザー操作やHTTPリクエストによるスクレイピング、並列処理、プロキシ設定、キャッシュ、サイトマップ、データ整形などを備えるフレームワークと説明されている。作者は複数のボット検出システムを回避できると主張しているが、その効果は独立に確認されていない。

## 目的・背景

- READMEは、スクレイピング用の機能や実装例をまとめ、開発時間を短縮するフレームワークとして紹介している。時間短縮や検出回避の効果は作者の説明であり、利用環境での結果は未確認。

## 依存関係

- READMEのブラウザー操作例では `botasaurus.browser` の `browser` と `Driver` を使用し、実行時にGoogle Chromeを起動すると記載されている。HTTPリクエスト例では `botasaurus.request` の `request` と `Request`、および `botasaurus.soupify` の `soupify` を使用する。READMEに記載された範囲を超える依存条件は不明。

## 実行条件

- README記載の例はPythonスクリプトとして実行する。インストールは `python -m pip install --upgrade botasaurus`、実行は `python main.py`。ブラウザー例ではGoogle Chromeを起動するとREADMEにある。対応OSや追加の実行条件はREADMEの提示範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `python -m pip install --upgrade botasaurus` でインストールする。2. `main.py` に `from botasaurus.browser import browser, Driver` を記述し、`@browser` を付けた関数内で `driver.get("https://www.omkar.cloud/")` と `driver.get_text("h1")` を使って見出しを取得し、辞書で返す。3. 関数を呼び出し、`python main.py` を実行する。READMEは出力先を `output/scrape_heading_task.json` と説明している。

## 変更履歴

- 2026-12-24: 初回登録
