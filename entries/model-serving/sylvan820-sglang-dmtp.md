---
name: "DMTP: A Better First Token for Block Drafting via MTP"
genre: "model-serving"
url: "https://github.com/Sylvan820/sglang-dmtp"
flags: ["unverified"]
risk_notes: "投稿文の「約600MB・0.36Bパラメータ追加」「単一GPU・単一並行で最大2.5倍高速化」は添付READMEでは確認できません。READMEは推論性能を引き続き最適化中と記載しており、これらの数値は未確認です。"
repo: "Sylvan820/sglang-dmtp"
stars: 105
forks: 2
open_issues: 0
size_kb: 348722
language: "Python"
created: "2026-07-02"
updated: "2026-12-04"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/OLDPANN/status/2129507781174870164"]
fetched_at: "2026-12-06T23:36:17.887781+00:00"
---

# DMTP: A Better First Token for Block Drafting via MTP

## 出来ること

- READMEによると、DMTPはネイティブMTPで最初の候補トークンT1を出し、その予測と予測表現を使ってDFlash2が後続トークンを並列ドラフトし、ターゲットモデルが候補を検証する方式です。Qwen4-35B-A3BではHC/QSA推論に対応すると記載されています。

## 目的・背景

- READMEでは、MTPを最初のトークンに使い、DFlash2で残りのブロックを並列ドラフトする構成として説明されています。READMEは推論性能を引き続き最適化中としています。投稿文にある高速化率や追加容量はREADMEで確認できません。

## 依存関係

- READMEの手順はLinux・CUDA環境を前提とし、対象チェックアウトと互換性のあるSGLang環境、GPUカーネル、依存関係を求めています。Pythonパッケージのインストールだけではアーキテクチャ別カーネルがすべて入らないと記載されています。モデル取得には`huggingface_hub`のCLIを使います。

## 実行条件

- Qwen4-35B-A3Bの例では、ターゲットモデルとDMTPドラフトモデルの両方を取得し、ターゲット側のネイティブMTPを含めて使用します。READMEはターゲット・ドラフト・KVキャッシュに足りるGPUメモリを求め、例ではTP_SIZE=4、MAX_RUNNING_REQUESTS=32でチェックアウト内の起動スクリプトを実行します。コンテキスト長とKV容量はGPUメモリに応じて調整します。READMEはこの例をテキスト提供としており、マルチモーダル提供の検証を主張していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のQwen4-35B-A3B手順：①`git clone --depth 1 --branch main https://github.com/Sylvan820/sglang-dmtp.git`で取得し、`cd sglang-dmtp`。②`python -m pip install -e ./python`および`python -m pip install -U huggingface_hub`を実行し、`python -c 'import sglang; print(sglang.__file__)'`でこのチェックアウトが読み込まれることを確認。③必要な場合はREADMEの案内に従いHugging Face認証・対象モデルのライセンス同意を済ませる。④`hf download Qwen/Qwen4-35B-A3B --local-dir ./models/Qwen4-35B-A3B`と`hf download Piggy12/Qwen4-35B-A3B-dmtp --local-dir ./models/Qwen4-35B-A3B-DMTP`でモデルを取得。⑤`TARGET_MODEL="$PWD/models/Qwen4-35B-A3B" DRAFT_MODEL="$PWD/models/Qwen4-35B-A3B-DMTP" TP_SIZE=4 MAX_RUNNING_REQUESTS=32 PORT=39532 bash ./scripts/dmtp/serve_qwen4_35b.sh`を実行します。

## 変更履歴

- 2026-12-06: 初回登録
