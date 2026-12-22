---
name: "borg_nlp"
genre: "other"
url: "https://github.com/racai-ai/borg-nlp"
repo: "racai-ai/borg-nlp"
stars: 3
forks: 0
open_issues: 0
size_kb: 2242
language: "Python"
created: "2026-11-25"
updated: "2026-12-14"
archived: false
license: "Apache-2.0"
commits_30d: 35
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/arnaudmercier/status/2135008023235932308"]
fetched_at: "2026-12-21T16:21:44.003197+00:00"
---

# borg_nlp

## 出来ること

- Python製のNLPパイプライン。トークン化、文分割、複数語トークン展開、品詞タグ付け、形態素解析、補題化、依存構造解析に対応するとREADMEに記載されています。ローカルモデルディレクトリまたはHugging Faceパイプラインから利用できます。

## 目的・背景

- Universal Dependenciesの300以上のツリーバンクで学習した単一モデルを提供するとREADMEに記載されています。詳細なツリーバンク別結果は公式リポジトリのRESULTS.mdを参照するよう案内されています。

## 依存関係

- Pythonパッケージとして `python -m pip install borg-nlp` で導入できます。Transformersの `pipeline()` 経由で使う場合、Hubリポジトリの `requirements.txt` に記載された依存関係を先に導入するようREADMEにあります。

## 実行条件

- ローカルモデル利用ではコンポーネント別フォルダーを含むモデルディレクトリを指定できます。指定しない場合、READMEでは `~/.borg_nlp/en/` を参照すると説明されています。推論は既定でローカルのハードウェアを使い、Transformers APIでは `device=-1` によりCPUを指定できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `python -m pip install borg-nlp` で導入し、Pythonから `from borg import nlp`、`pipeline = nlp()`、`sentences = pipeline("The cat sat on the mat.")` の順に実行します。READMEには、既定のアダプターをHugging Face Hubから取得する手順として記載されています。

## 変更履歴

- 2026-12-22: 初回登録
