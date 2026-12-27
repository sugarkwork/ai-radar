---
name: "GenericAgent"
genre: "agent-framework"
url: "https://github.com/lsdefine/GenericAgent"
repo: "lsdefine/GenericAgent"
license: "MIT"
stars: 14610
language: "Python"
created: "2026-01-16"
updated: "2026-12-26"
forks: 1694
open_issues: 216
commits_30d: 94
commit_cadence: "daily"
commits_90d: 100
size_kb: 48407
archived: false
flags: ["unverified"]
risk_notes: "READMEの成功率・低コスト・トークン効率などの効果主張と、自律動作のデモは独立に検証していません。README記載のPython 3.11/3.12推奨およびPython 3.14非互換の条件は、記載時点や依存関係の更新で変わる可能性があります。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131904386225860915"]
fetched_at: "2026-12-27T08:18:23.392963+00:00"
---

# GenericAgent

## 出来ること

- READMEによると、9つのツールとエージェントループで、ブラウザー、ターミナル、ファイルシステム、キーボード・マウス入力、画面認識、ADB経由のモバイル端末を扱う自律エージェントフレームワークです。タスクの実行経路を再利用可能なSkillとして保存する仕組みを説明しています。Claude、Gemini、Kimi、MiniMaxなどのモデルに対応するとREADMEは述べています。これらの機能・効果やデモは作者側の説明で、独立した動作検証はしていません。

## 目的・背景

- READMEは、事前にスキルを読み込むのではなく、タスクを解くたびにSkillを蓄積して能力を育てる設計方針を掲げています。コアを約3K行、エージェントループを約100行と説明しています。

## 依存関係

- READMEでは、コアにrequests、TMWebdriverのローカルサーバーにbeautifulsoup4、bottle、simple-websocket-server、aiohttpを挙げています。付属UIを使う場合は`[ui]`追加依存関係をインストールする手順です。

## 実行条件

- READMEはPython 3.11または3.12を推奨し、Python 3.14はpywebviewなどとの互換性がないと記載しています。Windows、Linux、macOS向けの導入方法が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのクローン導入手順は、`git clone https://github.com/lsdefine/GenericAgent.git`で取得し、リポジトリ内で`uv venv`、`uv pip install -e ".[ui]"`を実行、`mykey_template_en.py`を`mykey.py`へコピーしてLLM APIキーを設定する流れです。起動はTUIなら`python frontends/tui_v3.py`、Streamlit UIなら`python launch.pyw`と記載されています。

## 変更履歴

- 2026-12-27: 初回登録
