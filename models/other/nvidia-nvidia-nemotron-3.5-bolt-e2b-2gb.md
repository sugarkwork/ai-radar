---
name: "NVIDIA Nemotron 3.5 Bolt E2B 2GB"
genre: "other"
url: "https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E2B-2GB"
model: "nvidia/NVIDIA-Nemotron-3.5-Bolt-E2B-2GB"
license: "other"
flags: ["unverified"]
risk_notes: "リポジトリ名は「2GB」だが、カードのファイル情報ではQ4_K_M GGUFが4.09 GB。投稿の「軽量な2GB版」は実ファイルサイズとしては確認できず、本文では訂正して扱う。カードの利用手順は出典に基づく記載であり、実用・再現性は未確認。"
downloads: 48052
likes: 117
created: "2026-11-18"
updated: "2026-12-04"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:22:25Z"
---

# NVIDIA Nemotron 3.5 Bolt E2B 2GB

## 出来ること

- NVIDIAの説明では、Gemma-4-E2B-itを追加事後学習したテキスト入出力モデルで、複数ターンのツール利用、指示追従、入力へのグラウンディングを強化し、ローカルの音声・デバイスアシスタントや組み込み用途を想定しています。これは提供者による説明で、独立した性能確認ではありません。

## 目的・背景

- NVIDIAは低メモリ・低TTFTでの動作を意図した小型言語モデルとして説明しています。総パラメータ数は5B、実効パラメータ数は2Bと記載されています。

## 収録ファイル

- 対象リポジトリにはNemotron-3.5-Bolt-E2B-Q4_K_M.ggufがあり、カード上のファイルサイズは4.09 GBです。BF16版は別リポジトリへの案内があります。リポジトリ名の「2GB」はこのGGUFのファイルサイズとは一致しません。

## 実行条件

- 公式カードはTransformers、llama.cpp、vLLM、SGLangなどでの利用例を掲載しています。llama.cppの例では、モデルをダウンロードし、CUDA 13対応のllama.cppサーバーコンテナをGPU付きで起動、コンテキスト長を65536に設定します。カード記載の推奨サンプリングはtemperature 1.0、top_p 0.95です。実際に必要なVRAMや各環境での動作は確認していません。

対応言語: NVIDIAは英語に加え、フランス語、ドイツ語、イタリア語、日本語、スペイン語、中国語を事後学習で扱ったと記載。これは事後学習データの言語であり、網羅的な対応保証ではない。（出典: https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E2B-2GB）
日本語対応: 日本語は事後学習で扱った言語として明記され、対象は多言語推論・翻訳タスク。日本語での品質や全用途での対応を保証する記載ではない。（出典: https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Bolt-E2B-2GB）

## 使い方

- 公式カードの例では、Hugging Face CLIでGGUFファイルをダウンロードし、llama.cppサーバーを起動してOpenAI互換の`/v1/chat/completions`へリクエストします。Transformersでは`pipeline("text-generation", model="nvidia/NVIDIA-Nemotron-3.5-Bolt-E2B-2GB")`の例があります。非同期ツール呼び出しでは、ツール結果が遅れる場合、直後のターンでpending状態をtoolメッセージとして返し、結果到着後に構造化したツール結果をuserメッセージで渡す手順が説明されています。これらは公式カードの手順で、実行・再現性は未確認です。

## 変更履歴

- 2026-12-15: 初回登録
