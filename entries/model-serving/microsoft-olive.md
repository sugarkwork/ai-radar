---
name: "Microsoft Olive"
genre: "model-serving"
url: "https://github.com/microsoft/Olive"
repo: "microsoft/Olive"
license: "MIT"
stars: 92
language: "Python"
created: "2019-08-12"
updated: "2026-12-20"
forks: 29
open_issues: 118
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 50
size_kb: 120239
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるMCP・Skills関連コンポーネントとMuseによる環境確認・インストール支援は、確認したREADMEでは記載を確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xGky/status/2137197812701872349"]
fetched_at: "2026-12-27T19:21:25.467091+00:00"
---

# Microsoft Olive

## 出来ること

- モデルと対象ハードウェアに応じて最適化手法を組み合わせ、クラウドまたはエッジで推論するためのONNXモデルを出力する。READMEのクイックスタートではQwen2.5-0.5B-Instructをint4量子化し、ONNXグラフを取得・最適化する例を示している。

## 目的・背景

- 精度やレイテンシなどの制約を考慮し、推論に適したONNXモデルを生成するためのツールキットとして説明されている。実行効率や精度の改善幅は、対象モデル・ハードウェア・設定に依存し、ここでは独立に測定していない。

## 依存関係

- READMEのクイックスタートは仮想環境またはconda環境を推奨し、`olive-ai`、`transformers`、`onnxruntime-genai` のインストールを案内している。追加機能にはオプション依存関係がある。

## 実行条件

- READMEはPythonパッケージとしてのCLI利用例を掲載し、Windows向けにHugging Face Hubのシンボリックリンク警告への対処も説明している。対応OSやハードウェアの網羅的な条件は、このREADME抜粋だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例は、環境を用意して `pip install olive-ai`、`pip install transformers onnxruntime-genai` を実行し、`olive optimize --model_name_or_path Qwen/Qwen2.5-0.5B-Instruct --precision int4 --output_path models/qwen` を実行する流れ。PowerShell用のコマンド例も掲載されている。

## 変更履歴

- 2026-12-27: 初回登録
