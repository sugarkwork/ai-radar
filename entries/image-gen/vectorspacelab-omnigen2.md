---
name: "OmniGen2"
genre: "image-gen"
url: "https://github.com/VectorSpaceLab/OmniGen2"
repo: "VectorSpaceLab/OmniGen2"
license: "Apache-2.0"
stars: 4121
language: "Jupyter Notebook"
created: "2025-06-06"
updated: "2026-03-20"
forks: 40
open_issues: 100
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 330179
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2135000332401025262"]
fetched_at: "2026-12-22T00:50:45.316925+00:00"
---

# OmniGen2

## 出来ること

- 公式READMEは、OmniGen2の機能として画像内容の理解・分析、テキストからの画像生成、指示に基づく画像編集、人物・参照物・シーンなどの入力を組み合わせたin-context generationを挙げている。これらはREADMEに記載された機能説明であり、この候補の調査では実機での動作や出力品質を独立検証していない。

## 目的・背景

- READMEによると、OmniGen2はテキストと画像のモダリティに別々のデコード経路を持ち、パラメータを共有せず、画像トークナイザーを分離した生成モデル。READMEは視覚理解、テキストからの画像生成、指示に基づく画像編集、in-context generationを主な機能として紹介している。

## 依存関係

- READMEの推奨手順ではPython 3.11のconda環境、PyTorch 2.6.0とtorchvision、requirements.txtのパッケージを使う。flash-attn 2.7.4.post1はCUDA 12.4との互換性を意図した推奨インストールとして記載されているが、READMEはflash-attnなしでも実行可能としている。

## 実行条件

- READMEはPyTorchのCUDA版を選ぶ手順を示し、CUDA 12.4向けのPyTorchインストール例を掲載している。flash-attnの記載バージョンはCUDA 12.4との互換性を想定し、CUDA 12.6利用時などは新しい版を使える場合があるとしている。READMEにある手順・条件の範囲で記載しており、ここでは環境別の実行確認をしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例に沿って、リポジトリをcloneして移動し、必要ならPython 3.11のconda環境を作成・有効化する。PyTorch 2.6.0とtorchvisionを利用するCUDA版でインストールし、`pip install -r requirements.txt`を実行する。flash-attnは任意で、READMEはCUDA 12.4向けに`pip install flash-attn==2.7.4.post1 --no-build-isolation`を例示している。例の実行は用途に応じて`bash example_understanding.sh`、`bash example_t2i.sh`、`bash example_edit.sh`、`bash example_in_context_generation.sh`。

## 変更履歴

- 2026-12-22: 初回登録
