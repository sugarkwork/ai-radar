---
name: "Acompañante de salud"
genre: "other"
url: "https://github.com/anawolfdev/acompanante-salud"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEによると試験段階で、通知は保証されず、医療助言を行わない。クラウドの試験運用は非公開で、架空データのみを使用。ライセンスは確認できない。記載された機能・条件の独立検証はしていない。 GitHub APIでライセンスを確認できていません。"
repo: "anawolfdev/acompanante-salud"
stars: 3
forks: 2
open_issues: 3
size_kb: 254
language: "Python"
created: "2026-11-04"
updated: "2026-12-26"
archived: false
commits_30d: 7
commits_90d: 48
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/anawolfdev/status/2132172454755725742"]
fetched_at: "2026-12-26T23:44:04.542609+00:00"
---

# Acompañante de salud

## 出来ること

- READMEでは、診察・検査・予防接種などの予定と準備事項を記録し、設定された時刻にリマインダーを出すアプリとして説明されている。通知先はTelegramまたは画面表示。血圧、薬、健康履歴、繰り返しタスクの記録や、Telegram上での予定等の変更・削除にも対応すると記載されている。

## 目的・背景

- 予定と事前準備を忘れにくくする健康予定表を目指すとREADMEに記載。短く明瞭なメッセージと、スクリーンリーダーで聞き取りやすい表示を意図している。

## 依存関係

- READMEではPython 3.10以降を要求し、`requirements-dev.txt`から依存関係をインストールする手順を示している。Telegram通知にはTelegram botの設定が必要。AI接続先としてGemini、Groq、OpenRouter、Ollamaを切り替え可能と説明しているが、各サービスの利用条件や個別の依存関係はこのREADMEだけでは確認できない。

## 実行条件

- README記載の基本手順は、仮想環境を作成・有効化し、依存関係をインストールして`.env`を用意した後、テストとデモを実行するもの。macOSでは付属スクリプトによる自動起動手順も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクトディレクトリで仮想環境を作成して有効化し、`pip install -r requirements-dev.txt`を実行。`.env.example`を`.env`にコピーし、`python -m pytest`と`python -m acompanante demo`で確認する。Telegram通知を使う場合はREADME記載の設定が別途必要。

## 変更履歴

- 2026-12-26: 初回登録
