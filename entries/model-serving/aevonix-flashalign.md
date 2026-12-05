---
name: "FlashAlign"
genre: "model-serving"
url: "https://github.com/Aevonix/FlashAlign"
repo: "Aevonix/FlashAlign"
license: "AGPL-3.0"
stars: 158
language: "Python"
created: "2026-10-31"
updated: "2026-11-18"
forks: 19
open_issues: 3
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 69070
archived: false
flags: ["unverified"]
risk_notes: "README記載の拒否数比較は自動判定によるもので、人手監査とより広い能力評価は未完了です。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/rS_alonewolf/status/2124698110027006040"]
fetched_at: "2026-11-23T12:13:00.538852+00:00"
---

# FlashAlign

> 出典の確認日時: 2026-11-23 12:12 UTC ～ 2026-11-23 12:13 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- モデルに永続的な変更を加えず、対応するベース／量子化済み重みでアラインメントプロファイルをリクエスト単位に適用します。承認済みの利用者・チャネルだけに適用する設定と、経由する全リクエストに適用するAlways On設定があります。Hermes、OpenClaw、自作ハーネスやOpenAI互換クライアントとの利用方法がREADMEに案内されています。

## 目的・背景

- READMEはスタータープロファイルの主な用途を拒否の低減と説明しています。また、未承認の利用者やチャネルからの利用を制限する設定は、改変モデルが悪意あるプロンプトインジェクション経由で悪用されるリスクを減らす目的としています。ツール出力に対する保護はハーネス側の保護に依存すると記載されています。

## 依存関係

- README記載の対応モデルとエンジンの組み合わせは、DeepSeek V4.1 Flash 1017がvLLM／TensorFold、GLM 5.3 FullがTensorFold、GLM 5.3 FlashがTensorFold／SGLang、Qwen3.8-27BとGemma 4 26B A4BがTensorFold／vLLM／SGLang／llama.cppです。管理推論はLinuxとNVIDIA GPU上で動作すると説明されています。

## 実行条件

- READMEの導入例は`git clone https://github.com/Aevonix/FlashAlign.git`、`cd FlashAlign`、`bash ./install.sh --auto`です。モデルを先にダウンロードし、セットアップウィザードでモデルとハーネスを検出してプロファイルやエンジンを設定する手順です。個別のモデル・エンジンのハードウェア要件は互換性資料を参照するよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの導入例に従ってリポジトリを取得し、`bash ./install.sh --auto`を実行します。セットアップ後は`bash ./flashalign.sh status`や`bash ./flashalign.sh profile list`で状態とプロファイルを確認できます。Doctorの合成リクエストは`--probe`を指定した場合のみ送信されると説明されています。

## 変更履歴

- 2026-12-05: 初回登録
