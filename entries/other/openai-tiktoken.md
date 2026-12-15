---
name: "tiktoken"
genre: "other"
url: "https://github.com/openai/tiktoken"
repo: "openai/tiktoken"
license: "MIT"
stars: 19842
language: "Python"
created: "2022-12-01"
updated: "2026-11-08"
forks: 1729
open_issues: 181
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 122
archived: false
flags: ["unverified"]
risk_notes: "READMEには対応OS、必要なPythonのバージョン、実行環境の詳細な条件は記載されていない。性能比較はREADME記載の特定条件での測定結果であり、他の環境での性能を示すものではない。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/zodchiii/status/2132162330683453734"]
fetched_at: "2026-12-15T06:42:48.820367+00:00"
---

# tiktoken

## 出来ること

- OpenAIモデル向けのBPEトークナイザー。READMEには、エンコーディングの取得、テキストのトークン化と復元、モデル名に対応するエンコーディングの取得が例示されている。また、独自のEncodingオブジェクトを作成したり、プラグイン機構で独自エンコーディングを登録したりする手順がある。

## 目的・背景

- READMEは、言語モデルがテキストをトークンの列として扱うこと、BPEがテキストをトークンに変換する方法であることを説明している。トークン化の可逆性や圧縮などの性質も説明されているが、これらはREADMEの記述。

## 依存関係

- READMEにある基本の導入手順は `pip install tiktoken`。プラグイン拡張の例では `setup.py` の `install_requires=["tiktoken"]` が示されている。

## 実行条件

- READMEにはPythonのコード例とpipによる導入方法がある。対応OS、Pythonのバージョン、その他の実行条件はREADMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install tiktoken` で導入し、`import tiktoken` の後に `tiktoken.get_encoding("o200k_base")` でエンコーディングを取得する。READMEには `enc.decode(enc.encode("hello world"))` でトークン化後に復元する例も掲載されている。独自エンコーディングのプラグイン登録は、`tiktoken_ext` 名前空間パッケージと `ENCODING_CONSTRUCTORS` を用意し、拡張を `pip install` する手順がREADMEに記載されている。

## 変更履歴

- 2026-12-15: 初回登録
