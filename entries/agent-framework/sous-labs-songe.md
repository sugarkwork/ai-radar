---
name: "Songe"
genre: "agent-framework"
url: "https://github.com/sous-labs/songe"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。READMEはLM Studio（macOS）とvLLM（Linux）を一連の動作確認済みとし、AMDの学習対応は記載されているが一連の動作確認済みには含めていない。"
repo: "sous-labs/songe"
stars: 1356
forks: 114
open_issues: 59
size_kb: 3251
language: "Python"
created: "2026-11-20"
updated: "2026-12-19"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/TheArthiAI/status/2134680250592149655"]
fetched_at: "2026-12-20T23:40:00.164272+00:00"
---

# Songe

## 出来ること

- READMEによると、エージェントとローカルモデルサーバーの間にOpenAI互換プロキシを置き、会話を記録する。Quick Dreamは好みをモデルの指示に追加し、Deep Dreamは練習場面を生成してLoRAを学習する。作者は自分の会話で比較し、改善した版のみを使用する設計と説明している。

## 目的・背景

- ローカルモデルに対する修正や明示した好み、ツールのエラーを学習用の教訓として利用する。外部モデルによるFrontier distillationは任意で、READMEでは既定で無効とされる。

## 依存関係

- Python 3.11以降。uv、pipx、または仮想環境内のpipで導入できる。学習にはApple Silicon上のMLX、またはNVIDIA・AMD GPU向けのPyTorchを使用する。llama.cpp利用時はllama-serverを別途インストールする。

## 実行条件

- ローカルモデルサーバーとエージェントが必要。READMEはLM Studio、vLLM、Ollama、llama.cpp、mlx-lmを対応サーバーとして挙げる。GPUがない場合はプロキシと記録のみで、学習は行わない。AMDのROCmはLinux向け。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ローカルモデルサーバーを起動する。
2. `uv tool install songe` または `pipx install songe` を実行する。
3. `songe init` を実行し、表示された変更内容を確認する。
4. エージェント側でSongeのモデルを選ぶ。
5. `songe open` でダッシュボードを開き、Dreamを開始する。Codex CLIは初期設定の自動構成対象外で、READMEには手動設定例がある。

## 変更履歴

- 2026-12-20: 初回登録
