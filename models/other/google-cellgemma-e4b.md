---
name: "CellGemma E4B"
genre: "other"
url: "https://huggingface.co/google/cellgemma-e4b"
model: "google/cellgemma-e4b"
license: "apache-2.0"
downloads: 26741
likes: 983
created: "2026-09-27"
updated: "2026-12-01"
flags: ["unverified"]
risk_notes: "README掲載のベンチマーク値は提供者による報告で、独立評価ではない。臨床診断・患者ケア・医療判断には使用せず、生物学的仮説や候補標的は実験室で独立検証するよう公式カードが注意している。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:27:04Z"
---

# CellGemma E4B

## 出来ること

- 公式モデルカードによると、CellGemmaは基準となる細胞の遺伝子発現と摂動条件を入力し、平均シフトを基準とした残差の差次的発現遺伝子を順位付きで予測する。小分子薬、単一・組み合わせCRISPR摂動、サイトカイン、臨床研究データを含む10の公開摂動データセットで調整したと説明されている。連続的な発現量やlog-fold changeへの再構成は、データセット別ExpressionDecoderを使う。個別の予測精度や実用効果を保証するものではない。

## 目的・背景

- 公式説明では、Gemma 4 E4Bを基盤に、ヒトのタンパク質コード遺伝子記号を専用トークンとして追加した非会話型モデル。細胞状態と介入条件に基づく転写応答の予測を目的とし、出力は上昇・低下する遺伝子の順位付きリスト。

## 収録ファイル

- 公式リポジトリにはモデル、拡張トークナイザー、データセット別ExpressionDecoderと設定・平均変化データが含まれる。対応データセットと同梱decoderの一覧はREADMEを参照。

## 実行条件

- READMEの推論例はPython、Transformers、PyTorch、Accelerate、Safetensors、huggingface_hubを使用し、モデルをdevice_map="auto"、bfloat16でロードする。モデルカード記載は総計8B（埋め込み込み）、実効4.5Bパラメータ、コンテキスト長16K。必要な実機メモリや速度は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEは `pip install -U transformers torch accelerate safetensors huggingface_hub` と、AutoTokenizerおよびAutoModelForCausalLMによるロード例を掲載している。入力は摂動条件、基準細胞の上位1,000遺伝子、データセット全体の平均シフト予測を含む所定形式のプロンプト。薬剤条件には薬剤名・SMILES・濃度、遺伝子ノックダウン例には知識グラフ文を用いる。モデルが残差遺伝子を生成し、連続発現量やLFCの再構成には対応するデータセット用decoderを使う。これはREADMEに記載された手順であり、実行はしていない。

## 変更履歴

- 2026-12-15: 初回登録
