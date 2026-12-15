---
name: "Qwen4-35B-A3B-dmtp"
genre: "model-serving"
url: "https://huggingface.co/Piggy12/Qwen4-35B-A3B-dmtp"
model: "Piggy12/Qwen4-35B-A3B-dmtp"
license: "apache-2.0"
downloads: 2975
likes: 11
created: "2026-12-04"
updated: "2026-12-04"
flags: ["unverified"]
risk_notes: "投稿の「最大2.5倍」等の性能値は投稿者の主張であり、独立実測として確認していない。モデルカードは公開ランタイムのGPUエンドツーエンド検証が進行中で、性能最適化中と記載。利用時は対象GPU・チェックポイント・設定で正しさと性能を検証する必要がある。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2129501679947239709"]
fetched_at: "2026-12-15T07:48:17Z"
---

# Qwen4-35B-A3B-dmtp

## 出来ること

- Qwen4-35B-A3BのネイティブMTPで最初の候補トークンを生成し、DMTPの並列ドラフトで続きの候補を提案、ターゲットモデルで検証する推測デコード用ドラフトモデル。モデルカード掲載の公開ベンチマーク値はGSM8K 4.6154、HumanEval 3.8242、MATH500 4.3418（いずれも検証あたりの受理長。ターゲット補正またはボーナストークンを含む）であり、速度向上率を示す値ではない。

## 目的・背景

- ネイティブMTPの初回候補とDFlash2形式の並列ドラフトを組み合わせ、ブロック単位で候補を作成してターゲットが検証する方式。カードによると、このドラフトはagent、vision-language、長文脈タスクを主とするCPTデータで訓練され、codingデータ等で追加SFTできる。これらは配布者の説明であり、独立した性能検証を意味しない。

## 収録ファイル

- BF16のドラフト重み（model.safetensors、候補セレクターとMTP残差アダプターを含む）と構成ファイルconfig.json。約359Mパラメータ。カードはドラフト重みのみのリポジトリと説明し、対応するターゲットモデル、ネイティブMTP、tokenizer、共有token embeddings、language-model headは別途必要としている。

## 実行条件

- カード記載の手順はCUDA環境と、このチェックアウトに合うカーネル・依存関係を前提とし、GPUメモリに応じてCONTEXT_LENGTHとMAX_TOTAL_TOKENSを設定する。SGLang互換環境が必要で、Pythonパッケージのインストールだけではアーキテクチャ固有カーネルがすべて揃わない場合がある。ターゲットにはネイティブMTPが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのQuick Startに従い、`git clone --depth 1 --branch main https://github.com/Sylvan820/sglang-dmtp.git`でランタイムを取得し、`cd sglang-dmtp`、`python -m pip install -e ./python`を実行する。`hf download Qwen/Qwen4-35B-A3B --local-dir ./models/Qwen4-35B-A3B`と`hf download Piggy12/Qwen4-35B-A3B-dmtp --local-dir ./models/Qwen4-35B-A3B-dmtp`でターゲットとドラフトを取得する。次に`TARGET_MODEL="$PWD/models/Qwen4-35B-A3B" DRAFT_MODEL="$PWD/models/Qwen4-35B-A3B-dmtp" TP_SIZE=4 MAX_RUNNING_REQUESTS=32 PORT=39532 bash ./scripts/dmtp/serve_qwen4_35b.sh`で起動する。TP_SIZE、コンテキスト長、総トークン容量はGPUメモリに合わせる。これはモデルカード掲載の手順で、ここでは実行・再現確認していない。

## 変更履歴

- 2026-12-15: 初回登録
