---
name: "Dexter-1 0.8B"
genre: "coding-agent"
url: "https://huggingface.co/SteelmanLabs/Dexter-1-0.8B"
model: "SteelmanLabs/Dexter-1-0.8B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "ベンチマーク結果はモデルカードに掲載された作者の報告で、独立検証は確認できていない。カードの記載ではDexterのGPU実行時間が費用に含まれず、詳細な評価条件も限定的。実用性能は利用環境やタスクにより異なる。"
downloads: 6231
likes: 819
created: "2026-12-10"
updated: "2026-12-18"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2133035660579631450"]
fetched_at: "2026-12-26T06:06:28Z"
---

# Dexter-1 0.8B

## 出来ること

- 短い指示と画面情報を受け取り、カーソルの移動、クリック、ドラッグ、スクロールなどの操作を予測するGUI操作向けVision-Language-Actionモデル。モデルカードでは、LLMプランナーの操作役として使う構成と単体利用の両方を説明している。

## 目的・背景

- 画面上の操作を担う小型モデルとして公開。モデルカードによると、0.8Bパラメータで、Hcompany/Holo-3.1-0.8Bをベースとする。

## 収録ファイル

- Hugging Faceのモデル配布ページにDexter-1 0.8Bの重みとモデル設定ファイルを掲載。サーバー、クライアント、MCP実装およびセットアップ手順は作者の公式GitHubリポジトリで公開されている。

## 実行条件

- モデルカードはローカル推論にApple Silicon搭載Macを挙げ、品質が低下し操作失敗が起こりうるとしている。4090クラスGPUでのサーバー起動例も掲載。サーバーとクライアントが必要。OS別のMCPランチャー条件やLinux依存関係は公式リポジトリREADMEを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの例では、リポジトリからサーバーを起動し、クライアントをWebSocketエンドポイントへ接続する。MCPプラグインとしてClaude Code、Codex、Piに導入する手順もREADMEに記載されている。モデル設定はHugging Face配布のmodel_settings.jsonから読み込む。

## 変更履歴

- 2026-12-26: 初回登録
