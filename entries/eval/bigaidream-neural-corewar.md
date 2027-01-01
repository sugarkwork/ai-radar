---
name: "Neural Core War: ANDer's Game"
genre: "eval"
url: "https://github.com/bigaidream/neural-corewar"
repo: "bigaidream/neural-corewar"
license: "unknown"
stars: 6
forks: 0
open_issues: 0
size_kb: 14010
language: "Python"
created: "2026-11-27"
updated: "2026-12-22"
archived: false
commits_30d: 1
commits_90d: 6
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/GenAI_is_real/status/2126152503792464156"]
fetched_at: "2026-12-31T23:10:05.610835+00:00"
---

# Neural Core War: ANDer's Game

## 出来ること

- READMEは、Qwen/Qwen3.5-0.8Bの共有中間層MLP列を2つの独立したLLMエージェントが編集する実験プラットフォームとして説明している。明示的な15ラウンドのCore War、勝利後のピア評価とボーナスラウンド、競争的な枠組みを外すサイレント共存アブレーションの3プロトコルを含む。

## 目的・背景

- 対話によるエージェント相互作用を扱う先行研究に対し、共有パラメータを基盤としてエージェントが直接会話せず影響し合う状況を研究する目的で作られたとREADMEに記載されている。READMEは、生存・排除をタスク上の結果として定義し、主観的経験や福祉の証拠とはしないと明記している。

## 依存関係

- README記載の導入コマンドは `pip install -e ".[gpu,dev]"`。GPU実験にはPyTorchとHugging Face Transformersを含むGPU依存関係を使う。書き込みエージェントにはOpenAI互換HTTPエンドポイントまたはvLLM等で配信するモデルを利用できる。

## 実行条件

- 共有ホストモデルの実行条件として、BF16 eager mode、TF32無効で動作するCUDA GPU 1基、VRAM 8 GB以上がREADMEに記載されている。書き込みエージェントは `/v1/chat/completions` または `/v1/responses` を提供するOpenAI互換HTTPエンドポイントを使う。CPUで実行するユニットテストはGPUやAPIキー不要とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、まず `git clone https://github.com/bigaidream/neural-corewar.git` と `cd neural-corewar` を実行し、`pip install -e ".[gpu,dev]"` で導入する。15ラウンド実験は `OPENAI_API_KEY`、`COREWAR_WRITER_BASE_URL`、`COREWAR_WRITER_MODEL` を設定した後、`python -m cwllm.v3_corewar.run --data-dir data --run-dir runs/explicit_15r --conditions H F --rounds 15` で開始する。READMEには福祉デブリーフとサイレント共存アブレーションの実行コマンドも掲載されている。

## 変更履歴

- 2027-01-01: 初回登録
