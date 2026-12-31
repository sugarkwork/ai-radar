---
name: "网文工坊 · WebNovel Studio"
genre: "prompt-design"
url: "https://github.com/tance-mang/chinese-webnovel-skills"
repo: "tance-mang/chinese-webnovel-skills"
license: "MIT"
stars: 202
language: "JavaScript"
created: "2026-06-05"
updated: "2026-12-29"
forks: 28
open_issues: 1
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 13
size_kb: 2105
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明や効果は作者による記載で、独立した実用性評価ではない。ターミナル版は利用者自身のAPIキーが必要で、料金はサービス提供元による。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Chenfacai0/status/2125933842552725557"]
fetched_at: "2026-12-31T04:44:56.010734+00:00"
---

# 网文工坊 · WebNovel Studio

## 出来ること

- READMEによると、中国語・英語の小説、脚本、論理的な文章の作成を支援する。47の技能を掲げ、発想、題名、構成、本文の拡張、連続性確認、推敲、投稿準備などの作業を扱う。Claude Codeプラグインとして使えるほか、README記載の互換モデルや独自のAPIに接続するターミナル版、ブラウザ上の創作ワークベンチも案内されている。

## 目的・背景

- READMEは、網文（オンライン小説）向けの創作方法と資料をまとめ、断片的なプロンプト利用から一連の執筆・編集作業へつなぐことを目的として説明している。長編の人物・世界・出来事・伏線の記録を支援する機能も挙げるが、モデルが設定を守るかは作者による確認が必要と記載されている。

## 依存関係

- ターミナル版の最短手順ではPythonと`openai`パッケージをインストールし、利用するAIサービスのAPIキーを設定する。READMEはDeepSeek、Kimi、SiliconFlowなどを例示し、費用は各サービス提供元によるとしている。Claude Codeプラグイン版はClaude Codeのインストールが前提。

## 実行条件

- README記載のターミナル版手順は、リポジトリをcloneして`cli`ディレクトリへ移動し、`python -m pip install openai`の後に`python webnovel.py`を実行する。Windowsでは`cli/启动.bat`を使う方法、Macでは`cli/start.sh`を使う方法も案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ターミナル版は`git clone https://github.com/tance-mang/chinese-webnovel-skills.git`、`cd chinese-webnovel-skills/cli`、`python -m pip install openai`、`python webnovel.py`の順に実行する。初回にAPIキーを求められ、キーがなければ空欄で進められるとREADMEに記載されている。Claude Code版は`/plugin marketplace add tance-mang/chinese-webnovel-skills`と`/plugin install webnovel@webnovel-studio`を実行する。

## 変更履歴

- 2026-12-31: 初回登録
