---
name: "Jev-Mem"
genre: "rag"
url: "https://github.com/libingzheren/Jev-Mem"
repo: "libingzheren/Jev-Mem"
license: "MIT"
stars: 302
language: "Python"
created: "2026-09-20"
updated: "2026-09-28"
forks: 28
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3018
archived: false
flags: ["unverified"]
risk_notes: "LoCoMoの品質・速度の数値はREADMEが論文の報告として引用している値で、独立検証ではない。デモは決定論的なモック判断・埋め込みを使い、品質測定を行わない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2131018797427417270"]
fetched_at: "2026-12-28T02:42:52.923813+00:00"
---

# Jev-Mem

## 出来ること

- 観察データを保持し、意味・時間・因果・エンティティの関係グラフを使ってエージェントの記憶を構築・検索する。System-Oneコントローラーが記憶の分類、検索経路、探索予算、候補評価、証拠の充足度を制御し、System-Twoの言語モデルが選択された証拠から回答を生成する。判断のトレースを確認できる。

## 目的・背景

- 長時間稼働するエージェントが、セッションをまたぐ利用者の好みや出来事を保持し、履歴が増えても関連する証拠を検索できるようにする目的で、頻繁なメモリ判断と回答生成の深い推論を分離する。LoCoMoの性能値はREADME記載の論文報告であり、実装の独立評価ではない。

## 依存関係

- READMEのクイックスタートはrequirements.txtをインストールする。標準プロファイルの埋め込みバックエンドminilmは初回利用時にモデルをダウンロードする。Laya利用ではPyTorchまたはApple Silicon/MLX向けの追加インストール手順が案内されている。依存パッケージの個別一覧はここで確認できたREADME本文に含まれていない。

## 実行条件

- Python 3.11以上。モックを使うデモはAPIキーやモデルのダウンロードなしで実行でき、依存関係の導入後はオフラインで動作するとREADMEに記載。ライブ実行ではJevのAPIキーと回答生成用のOpenAI互換プロバイダー設定を使い、設定に応じて費用が発生する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで `python3.11 -m venv .venv` を実行し、仮想環境を有効化して `python -m pip install -r requirements.txt`、続けて `python -m jev_mem.demo` を実行する。Windowsでは `.venv\Scripts\Activate.ps1` で有効化する。デモは合成データと決定論的なモック判断・埋め込みを使う。

## 変更履歴

- 2026-12-28: 初回登録
