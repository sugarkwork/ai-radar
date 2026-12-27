---
name: "Granite 4.1 3B weight-edited GGUF"
genre: "coding-agent"
url: "https://huggingface.co/mradermacher/granite-4.1-3b-weight-edited-GGUF"
model: "mradermacher/granite-4.1-3b-weight-edited-GGUF"
license: "apache-2.0"
downloads: 1746
likes: 0
created: "2026-12-10"
updated: "2026-12-10"
flags: ["unverified"]
risk_notes: "MBPP+の改善値などはモデル作者の記載した評価結果で、独立した再測定ではない。作者の記載では対象はPythonの特定プロンプト形式で、プログラムのロジック改善は対象外。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131396587045654994"]
fetched_at: "2026-12-27T16:44:46Z"
---

# Granite 4.1 3B weight-edited GGUF

## 出来ること

- IBM Granite 4.1 3Bをベースに、テストコード中の呼び出し名に合わせてPython関数名を出力しやすくする重み編集版。配布対象はmradermacherによるGGUF量子化モデル。元モデルカードの評価では、MBPP+のpass@1が60.6%から68.0%、HumanEval+は75.6%のまま、別由来の400問では87.8%から89.2%と記載されている。これらは作者記載の測定結果。

## 目的・背景

- 元モデルが、テストコードに関数呼び出し名が示されても別の名前で関数を書くことがある問題を対象にしている。作者によると、テスト呼び出しはあるが関数シグネチャがプロンプトにない形式での失敗を狙った編集で、アルゴリズムやプログラムロジックを改善する編集ではない。

## 収録ファイル

- GGUF量子化ファイルを複数の量子化形式で配布。ページ記載の一覧にはQ2_K、Q3_K_S、Q3_K_M、Q3_K_L、IQ4_XS、Q4_K_S、Q4_K_M、Q5_K_S、Q5_K_M、Q6_K、Q8_0、F16がある。サイズはおよそ1.5～6.9 GB。

## 実行条件

- 配布ページにはllama.cpp、Ollama、LM Studioなど互換アプリで利用できる旨と、複数の量子化ファイルが記載されている。必要なメモリ量は選ぶ量子化形式や実行環境に依存し、当該ページの確認範囲では一律の推奨環境は特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの案内に従い、利用するGGUF量子化ファイルを選んで互換アプリで読み込む。詳細な実行例と元モデルのロード方法は、リンク先の作者モデルカードに掲載されている。

## 変更履歴

- 2026-12-27: 初回登録
