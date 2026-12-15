---
name: "LSLM-1"
genre: "rag"
url: "https://huggingface.co/NoMusic/LSLM-1"
model: "NoMusic/LSLM-1"
license: "apache-2.0"
downloads: 2864
likes: 40
created: "2026-12-05"
updated: "2026-12-12"
flags: ["unverified"]
risk_notes: "298問の評価について、評価セットの詳細や再現条件を独立に確認していない。約360 tokens/sも作者の記載で、記載された実行環境での独立測定は未確認。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/rS_alonewolf/status/2129438181925830735"]
fetched_at: "2026-12-15T07:47:50Z"
---

# LSLM-1

## 出来ること

- 作者の説明では、約253Mパラメータの言語モデルが、ディスク上の知識パックを検索し、取得した文章を根拠に回答・引用する設計。知識パックを差し替えて回答対象を変更できるとしている。公式モデルページの評価表では、298問の環境内評価でLSLM-1は70%、単体では0%。パック内の値を変更した場合に変更後の値を回答した割合は90%と報告されている。いずれも作者による評価結果。

## 目的・背景

- モデルの重みに事実知識を多く保持させる代わりに、知識を外部パックに置き、モデルを文章理解・推論・検索ツール利用に寄せて小型化する試み。公式ページには算術の正答率0%、複数パック間の不一致を両方報告する課題の正答率6%という弱点も記載されている。

## 収録ファイル

- Hugging FaceのモデルページにSafetensors形式のモデルとGGUF形式の配布が掲載されている。モデルページ記載のライセンスはApache 2.0。公式READMEのアプリ構成には、モデル、llama.cpp実行ファイル、知識パックを用いるローカルアプリが記載されている。

## 実行条件

- モデルページにはTransformersでの読み込み例と、llama.cpp、Ollama、LM Studio等でGGUFを使う例がある。公式アプリREADMEはmacOS、Windows、Linuxを案内し、Git、約4GBの空き容量、Python環境のセットアップにuv、モデル実行用のllama.cpp、少なくとも1つの知識パックを必要条件としている。日本語を含む対応言語は確認できず不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformersでは `AutoModelForCausalLM.from_pretrained("NoMusic/LSLM-1")` と `AutoTokenizer.from_pretrained("NoMusic/LSLM-1")` で読み込む例が公式モデルページにある。公式アプリを使う場合、READMEではリポジトリを取得し、macOS/Linuxは `./install.sh`、Windowsは `install.bat` を実行。その後 `uv sync`、`uv run python run.py` で起動し、ブラウザーから `http://127.0.0.1:8765` にアクセスする手順が示されている。

## 変更履歴

- 2026-12-15: 初回登録
