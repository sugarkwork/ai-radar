---
name: "SkyCUA-27B"
genre: "agent-framework"
url: "https://huggingface.co/Accio-Lab/SkyCUA-27B"
model: "Accio-Lab/SkyCUA-27B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿にある約57GBという容量は、今回確認できた公式READMEでは裏付けられなかった。8.7倍は公開README上でSkyCUA-9BのMarsh Shot結果として掲載されており、27Bモデル一般の速度を示す値ではない。評価値はいずれも開発元の報告で、独立実測ではない。"
downloads: 16
likes: 48
created: "2026-12-31"
updated: "2026-12-31"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/mapte_fireball/status/2139159413416243236"]
fetched_at: "2027-01-02T09:57:14Z"
---

# SkyCUA-27B

## 出来ること

- スクリーンショットを入力としてGUI操作アクションを予測するcomputer-use agentモデル。公式READMEは、単一のバックボーンを使うfast action pathとvLLM generationを組み合わせる仕組みを説明している。README掲載のベンチマークでは、27B版はOSWorld-50、WebArena-282、ScaleWoB-162でベースラインを上回る一方、WebGames-22では下回る。数値は開発元の報告。

## 目的・背景

- computer-use agentの操作速度と複数段階タスクの判断品質を両立する研究プロジェクトとして公開されている。27B版はQwen3.8-27Bを基盤とする。

## 収録ファイル

- Hugging Face上のSkyCUA-27Bモデル配布。GitHub READMEには、完全なモデルディレクトリを使う推論手順、モデルファイル検証ツール、および学習・評価コードへの案内がある。

## 実行条件

- 公式vLLM手順はLinux x86-64、CUDA build toolchain、uv、Python 3.12を指定し、初回起動時にカーネルをコンパイルする。READMEはvLLM backendに加えてTransformers backendも記載している。必要GPUメモリや一般向けGPUでの速度は、確認した記載からは特定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEのvLLM例では、Python 3.12の仮想環境を作成し、requirements-vllm.txtを導入してMODELを完全なSkyCUA-27Bディレクトリに設定後、`skycua-serve --model "$MODEL" --backend vllm`を実行する。/readyzがreadyを返した後、examples/predict.pyに画像と操作指示を渡す。初回起動ではカーネルのコンパイルが行われる。

## 変更履歴

- 2027-01-02: 初回登録
