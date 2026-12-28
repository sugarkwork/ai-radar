---
name: "Intel Arc Pro B70 上で Inkling 2 Mini を動かす vLLM アダプターと最適化カーネル"
genre: "model-serving"
url: "https://github.com/Danmoreng/intel-b70-inkling2-mini-vllm"
repo: "Danmoreng/intel-b70-inkling2-mini-vllm"
license: "MIT"
stars: 3
language: "Python"
created: "2026-11-21"
updated: "2026-11-30"
forks: 3
open_issues: 4
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 66
size_kb: 4842
archived: false
flags: ["unverified"]
risk_notes: "記載された性能値はREADME上の作者側の測定報告であり、ここでは独立に再測定していない。添付READMEの末尾が途中で切れているため、記載範囲外の機能・依存関係・利用条件は不明。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2125561652661633085"]
fetched_at: "2026-12-28T21:15:25.097318+00:00"
---

# Intel Arc Pro B70 上で Inkling 2 Mini を動かす vLLM アダプターと最適化カーネル

## 出来ること

- READMEでは、32 GBのIntel Arc Pro B70 1基でInkling 2 Miniを動かし、vLLMベースのOpenAI互換サーバーとして提供する構成を説明している。画像入力、ツール呼び出し、ストリーミングにも対応すると記載。長文脈の処理やトークン毎秒などの数値はREADMEに掲載された作者側の測定報告で、独立した実測値ではない。

## 目的・背景

- Intel Arc Pro B70上でInkling 2 Miniを実行するためのvLLMアダプター、Intel XPU向けネイティブカーネル、起動スクリプトをまとめたリポジトリ。READMEは4-bit EXL3重みとadaptive DSpark speculative decodingを使う180 W構成を紹介している。

## 依存関係

- READMEに記載の構成はvLLM 0.33.0、PyTorch 2.15.0+xpu、Linux、Docker、動作するB70 render node。セットアップガイドではbuilder/runtimeイメージの準備とピン留めされたEXL3重みの取得を案内している。

## 実行条件

- README記載の最適化構成はIntel Arc Pro B70 1基（32 GB）。電力上限はホスト側で設定する。READMEの手順はリポジトリルートから実行し、カーネル確認・ビルド後に環境変数を指定して起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、まず `bash scripts/check-sycl.sh` と各種 `check-sycl.sh` コマンド、`bash scripts/build-loop-control.sh` を実行し、その後 `INKLING2_MAX_SEQS=2`、`INKLING2_PREFILL_PROFILE=optimized`、`INKLING2_VISION=1` などを設定して `bash scripts/serve-coding-agent.sh dspark` を起動する。詳細な準備手順はREADMEが案内する `docs/SETUP.md` を参照。

## 変更履歴

- 2026-12-28: 初回登録
