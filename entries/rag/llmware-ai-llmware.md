---
name: "llmware"
genre: "rag"
url: "https://github.com/llmware-ai/llmware"
repo: "llmware-ai/llmware"
license: "Apache-2.0"
stars: 14823
language: "Python"
created: "2023-09-29"
updated: "2026-10-01"
forks: 2913
open_issues: 103
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 10
size_kb: 1305845
archived: false
flags: ["unverified"]
risk_notes: "投稿者が報告した4ファイルの処理時間、検索・回答結果、インストール時の問題は独立に確認されていない。READMEはローカル実行を説明する一方、クラウドモデルにも対応すると記載しており、実行構成によってはクラウド利用となる。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/EthanLinAI/status/2134859523802448218"]
fetched_at: "2026-12-21T05:15:07.407091+00:00"
---

# llmware

## 出来ること

- 公式READMEでは、文書の解析・取り込み・テキスト分割・埋め込みを行うRAGパイプライン、テキスト検索・意味検索・ハイブリッド検索などを説明している。取得した情報をLLMに渡して推論する例も掲載。READMEによれば、ローカルやセルフホスト環境での利用に加え、OpenAI、Anthropic、Googleのクラウドモデルにも対応する。

## 目的・背景

- READMEは、知識を使うLLMアプリケーションを構築するための統合フレームワークと説明し、ローカル・プライベートな利用や、小さな計算資源での実行を目標としている。これらはプロジェクトの説明であり、個別構成でのプライバシーや性能を独立に実証したものではない。

## 依存関係

- READMEには、GGUF、OpenVINO、ONNX Runtime、ONNX Runtime QNN、Windows Local Foundry、PyTorchなど複数の推論方式が記載されている。埋め込み利用例ではモデルとベクターデータベースを指定する。具体的な必須依存関係は用途・構成により異なる。

## 実行条件

- READMEのバッジにはPython 3.10〜3.14が記載されている。Windows、Mac、Linuxを対象とし、AI PC、ノートPC、エッジ、セルフホスト環境での利用を説明している。利用する推論方式やモデルによる実行条件の詳細は、READMEの提示内容だけでは特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`Library().create_new_library("my_library")`でライブラリを作成し、`lib.add_files("/folder/path/to/my/files")`で文書フォルダを取り込む。必要に応じて`lib.install_new_embedding(embedding_model_name="mini-lm-sbert", vector_db="milvus", batch_size=500)`で埋め込みを設定し、`Query(lib).text_query("text query")`などで検索する。`Prompt().load_model(...)`を使い、検索結果をプロンプトに追加して推論する例もある。READMEのコード例であり、ここでは実機での再現性を確認していない。

## 変更履歴

- 2026-12-21: 初回登録
