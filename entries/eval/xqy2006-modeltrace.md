---
name: "ModelTrace"
genre: "eval"
url: "https://github.com/xqy2006/ModelTrace"
repo: "xqy2006/ModelTrace"
license: "MIT"
stars: 2547
language: "JavaScript"
created: "2026-08-27"
updated: "2026-12-23"
forks: 162
open_issues: 32
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 8
size_kb: 17428
archived: false
flags: ["unverified"]
risk_notes: "README記載のモデル名・カバレッジや判定性能は作者側の説明で、独立検証は未確認。候補外モデルは帰属を拒否するとされる。GPT参照データは公式Codexサブスクリプションから、Claude参照データはOAIProから収集したとの記載がある。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ruyi3699/status/2124209478535098838"]
fetched_at: "2026-12-26T15:22:50.592730+00:00"
---

# ModelTrace

## 出来ること

- READMEによると、3つの独立した長整数生成チャレンジから複数視点の出力指紋を抽出し、候補ライブラリにあるモデル系統と具体的な版を推定する。候補ライブラリ外のモデルは帰属を拒否すると説明されている。手動テスト、API自動テスト、指紋ライブラリの作成・追加に対応する。結果は決定的証拠ではないとREADMEに明記されている。

## 目的・背景

- 第三者API経由で利用しているモデルが名乗るモデル名と一致するかを、出力の数字列の特徴から候補ライブラリと照合する用途。READMEはGPT系・Claude系の参照指紋を掲載し、参照データの出所をそれぞれ公式Codexサブスクリプション、OAIProとしている。これらのカバレッジと判定に関する説明は作者の記載であり、独立した検証結果ではない。

## 依存関係

- Pythonバックエンド版は `requirements.txt` をインストールして起動する。ブラウザー版は静的ファイルで、READMEはバックエンド不要としている。API自動テストではOpenAI Chat Completions形式とAnthropic Messages形式を試すと説明されている。

## 実行条件

- Pythonバックエンド版は `python -m pip install -r requirements.txt` の後に `python start.py` で起動する。静的ブラウザー版は `python -m http.server 8080 -d static` で配信する。READMEにはOS別の対応条件や必要なPython版の記載は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- API自動テストはBase URL、API Key、モデル名、並行数を入力して実行する。既定の並行数は3で、README上はOpenAI Chat Completions形式とAnthropic Messages形式を試し、有効な回答3件を目標に判定する。手動テストでは3つのチャレンジを同じモデルへ送り、各回の完全な出力を貼り付ける。READMEによるとAPI Keyは現在のページからのリクエストにのみ使われ、ディスクには保存されない。

## 変更履歴

- 2026-12-26: 初回登録
