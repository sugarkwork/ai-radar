---
name: "tenet-lab"
genre: "model-serving"
url: "https://github.com/mrAndreyIsachenko/tenet-lab"
repo: "mrAndreyIsachenko/tenet-lab"
license: "Apache-2.0"
language: "Python"
created: "2026-11-08"
updated: "2027-01-02"
forks: 1
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 20902
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された速度、圧縮率、評価値、互換性および安全性の効果は独立に確認していない。READMEの一部のみが入力されており、依存関係・実行条件など未確認の詳細は不明。"
stars: 10
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ai_hakase_/status/2130166239951491451"]
fetched_at: "2027-01-02T07:33:34.045349+00:00"
---

# tenet-lab

## 出来ること

- READMEでは、`tenet inspect` によるローカルOllama/Hugging Face GGUFの検査、テンプレートやOllama設定の修正、VRAMに合わせた実行引数の提示、`tenet build` によるTOML/YAMLレシピの計画・実行、モデルの圧縮・変換・検証を案内している。速度や圧縮率、評価指標などの数値はREADMEに記載された作者の主張であり、独立実測ではない。

## 目的・背景

- READMEは、ローカル環境でのGGUF検査と実行設定の診断、および宣言的レシピによるモデル構築・検証を目的として説明している。

## 依存関係

- READMEのクイックスタートには`uvx tenet-lab`、`uvx --from tenet-lab`、Colab経路では`pip install "tenet-lab[bnb]"`が記載されている。依存パッケージの完全な一覧や各機能の追加依存関係は、提供されたREADME本文からは確認できない。

## 実行条件

- READMEにはCLI実行例と、Colab T4を使う経路が記載されている。必要なOS、最低ハードウェア要件、対応モデルの範囲は提供されたREADME本文だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例: `uvx tenet-lab`でローカル環境の検査を開始する。レシピの計画は`uvx --from tenet-lab tenet build --init compact-moe -o tenet.toml`に続けて`uvx --from tenet-lab tenet build tenet.toml --dry-run`。実行例は`tenet build recipes/qwen4_16b_compact.toml`。

## 変更履歴

- 2027-01-02: 初回登録
