---
name: "inferencekit-engines"
genre: "model-serving"
url: "https://github.com/KittenML/inferencekit-engines"
repo: "KittenML/inferencekit-engines"
license: "Apache-2.0"
stars: 0
language: "Python"
created: "2026-11-04"
updated: "2026-11-24"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 7
size_kb: 6116
archived: false
flags: ["unverified"]
risk_notes: "速度・品質に関する数値はREADME記載の報告であり、ここでは独立に再現確認していない。手順の実用性・再現性も未確認。個別エンジンごとに必要条件が異なるため、選択したフォルダのrequirementsとREADMEを確認すること。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/ai_hakase_/status/2121348389568651401"]
fetched_at: "2026-12-12T14:19:50.017656+00:00"
---

# inferencekit-engines

## 出来ること

- コミュニティが提供する、複数モデルとハードウェア向けの推論エンジン構成を掲載する。READMEには言語、動画、音声、画像モデル向けの構成があると記載されている。各構成は指定されたハードウェア、ベースライン、品質設定に基づくとしている。

## 目的・背景

- READMEによると、各エンジンの導入方法、実装、測定根拠を共有し、追加のモデルやハードウェア向けの貢献を受け付けるコミュニティ管理リポジトリ。

## 依存関係

- 各エンジンのフォルダに個別のrequirementsがある。Gemma 4の例では、フォルダ内に仮想環境を作成するinstall.shを使う。個別の依存パッケージは選択したエンジンのrequirementsで確認する。

## 実行条件

- READMEの例はGemma 4 26B-A4B NVFP4をRTX 5090で実行する構成。LTXフォルダはHugging Faceのログインが必要と記載されており、Drama3はApple M4 16 GB向けの別手順を参照する。条件はエンジンごとに異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Gemma 4 on RTX 5090の例: `git clone https://github.com/kittenml/inferencekit-engines`、`cd inferencekit-engines/gemma-4-26b-a4b-nvfp4_rtx-5090`、`./install.sh`、`./serve.sh`。READMEではserve.shがポート8000でOpenAI互換サーバーを起動し、別のターミナルで`./test.sh`を実行すると応答を1件表示すると説明している。実行前に選んだエンジンのrequirementsを確認する。

## 変更履歴

- 2026-12-12: 初回登録
