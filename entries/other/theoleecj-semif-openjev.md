---
name: "SemIf（旧OpenJev）"
genre: "other"
url: "https://github.com/TheoLeeCJ/SemIf-OpenJev"
flags: ["unverified"]
risk_notes: "Jevの非公開モデルや学習方法の再現ではなく、判定インターフェースを再現する独立研究。速度・精度は作者の測定結果。高速な状態再利用は実験的で、BF16では777件中5〜6件の判定が変化したと報告されている。"
repo: "TheoLeeCJ/SemIf-OpenJev"
stars: 5048
forks: 359
open_issues: 46
size_kb: 9507
language: "Python"
created: "2026-09-16"
updated: "2026-09-23"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2135729875768025555"]
fetched_at: "2026-12-23T22:26:11.160877+00:00"
---

# SemIf（旧OpenJev）

## 出来ること

- 実行時に指定した自然言語の条件と選択肢について、モデルのロジットから選択確率を取得する。共通の状態を複数の条件判定で再利用できる。

## 目的・背景

- エージェントの分岐や再試行などの小さな判断で、回答文を生成して解析する処理を省く。作者によると、RTX 3090上の21条件では直接判定が中央値1.023秒、JSON生成が5.332秒だった。両方式の選択は21件中18件で一致した。

## 依存関係

- Python 3.10以上。標準例はQwen/Qwen3.5-4Bを使用する。CPU版にはllama.cppとGGUFチェックポイント、Apple Silicon向けにはMLXまたはPyTorch/MPSの経路がある。

## 実行条件

- 標準のGPU手順ではCUDAと4B BF16モデルを保持できるGPUが必要。CPU版はローカルGGUFを指定する。sharedモードでは各行の状態が完全に同一である必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 仮想環境を作成して有効化し、リポジトリ内で `pip install -e '.[test]'` を実行する。続いて `CUDA_VISIBLE_DEVICES=0 semif-score --mode direct --model Qwen/Qwen3.5-4B --revision 851bf6e806efd8d0a36b00ddf55e13ccb7b8cd0a --input examples/decisions.jsonl --output results.jsonl` を実行する。

## 変更履歴

- 2026-12-23: 初回登録
