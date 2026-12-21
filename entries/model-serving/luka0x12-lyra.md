---
name: "Lyra-326M"
genre: "model-serving"
url: "https://github.com/luka0x12/Lyra"
flags: ["unverified"]
risk_notes: "READMEの実行手順はHugging Face側を参照している。そこにchat.pyが含まれるかは添付READMEから確認できない。学習時間・速度・消費電力量は作者の報告。"
repo: "luka0x12/Lyra"
stars: 2040
forks: 259
open_issues: 10
size_kb: 252
language: "Python"
created: "2026-12-02"
updated: "2026-12-03"
archived: false
license: "Apache-2.0"
commits_30d: 12
commits_90d: 12
commit_cadence: "weekly"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/Ryrenz/status/2134720514841059425"]
fetched_at: "2026-12-21T00:20:52.288340+00:00"
---

# Lyra-326M

## 出来ること

- 326Mパラメータのdecoder-only Transformerの事前学習、教師あり微調整、テキスト継続生成、ターミナルでの対話を扱う。READMEはHugging Face上のbase版とinstruct版を案内している。コードはApache-2.0、重みはCC-BY-NC-4.0と記載され、最終重みの商用利用は制限される。

## 目的・背景

- 作者は単一GPUでの学習パイプライン構築を報告している。FineWeb-Edu、Cosmopedia v2、Python-Eduを混合して事前学習し、約7.8万件で微調整したという。損失表示の集計誤りや再開時のチェックポイント問題もREADMEで紹介されている。

## 依存関係

- READMEの対話実行手順ではtorch、sentencepiece、safetensors、numpyをインストールする。取得にはGitを使用する。

## 実行条件

- 作者の学習環境はRTX 3060 Ti（8 GB VRAM）、RAM 32 GB。推論に必要な最小メモリ、対応OS、Pythonの最低バージョンはREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順。
```bash
git clone https://huggingface.co/luka0x12/Lyra-326M-Instruct
cd Lyra-326M-Instruct
pip install torch sentencepiece safetensors numpy
python chat.py
```

## 変更履歴

- 2026-12-21: 初回登録
