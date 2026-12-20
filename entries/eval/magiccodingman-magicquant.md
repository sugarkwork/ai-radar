---
name: "MagicQuant"
genre: "eval"
url: "https://github.com/magiccodingman/MagicQuant"
repo: "magiccodingman/MagicQuant"
license: "AGPL-3.0"
stars: 55
language: "C#"
created: "2025-12-02"
updated: "2026-12-20"
forks: 3
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5241
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとLinuxがキャンペーンでテストされたプラットフォームで、Windowsはビルド・回帰・CLIの自動チェックがある一方、Windowsでの全キャンペーンは未検証。対応状況はモデル、テンソル群マッピング、導入済みllama.cppツールチェーンに依存する。READMEは実機での本候補の動作確認を示すものではない。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/crazyMLguy/status/2134763346738221274"]
fetched_at: "2026-12-20T23:26:47.429912+00:00"
---

# MagicQuant

## 出来ること

- llama.cpp向けに、GGUF内の実際のテンソル割当を読み取り、互換性のある量子化レシピを組み合わせた混合精度候補を探索・測定する。サイズと出力分布の乖離（KLD）などの測定結果を比較し、モデルカード、測定結果、テンソルマップ、マニフェストを出力できる。README掲載の数値は既存キャンペーンの測定値であり、新たなベンチマークではない。KLDは特定の参照との出力分布の乖離を表し、タスク精度ではない。

## 目的・背景

- モデルのテンソルごとに圧縮への感度が異なることを踏まえ、固定の量子化レシピだけに頼らず、対象モデルやツールチェーンでサイズと忠実度のトレードオフを探索する。READMEは、MagicQuantを推論ランタイムや、能力低下なしに全モデルを小さくできる保証として位置づけていない。

## 依存関係

- 実行には.NET 10 SDKが必要。READMEはllama.cppのツールチェーンを前提とし、対応は導入済みツールチェーンやモデル、テンソル群マッピングに依存するとしている。

## 実行条件

- READMEによるとLinuxがキャンペーンでテストされたプラットフォーム。Windowsにはビルド、回帰、パッケージ済みCLIの自動チェックがあるが、全キャンペーンのWindows実行は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `dotnet tool install --global MagicQuant` でインストールし、`magicquant --version` でバージョンを表示する。`magicquant init-config --output config.yaml` で設定ファイルを生成し、モデル、アーキテクチャ、作業領域、出力先に合わせて編集する。

## 変更履歴

- 2026-12-20: 初回登録
