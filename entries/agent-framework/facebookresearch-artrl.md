---
name: "ArtRL"
genre: "agent-framework"
url: "https://github.com/facebookresearch/ArtRL"
repo: "facebookresearch/ArtRL"
license: "BSD-3-Clause"
stars: 84
language: "Python"
created: "2026-12-11"
updated: "2026-12-15"
forks: 8
open_issues: 2
commits_30d: 85
commit_cadence: "daily"
commits_90d: 85
size_kb: 10420
archived: false
flags: ["unverified"]
risk_notes: "READMEに掲載されたベンチマーク結果・性能効果は著者の報告であり、独立検証は確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2132961586017186243"]
fetched_at: "2026-12-26T07:26:23.825225+00:00"
---

# ArtRL

## 出来ること

- READMEによると、ArtRLはRL trainerの横でcoding agentを動かし、学習タスクを難しく／易しく書き換え、sandboxで検証して学習を止めずに更新する。失敗・成功rolloutを手掛かりにタスクを書き換える手法、別agentによるテスト作成、非同期処理が紹介されている。

## 目的・背景

- 固定タスクでは簡単すぎる課題や難しすぎる課題が学習信号として役立たなくなるという問題に対し、学習状況に合わせてタスクをオンラインで更新する枠組みとして説明されている。Terminal-Bench 2.1等の性能値はREADMEに記載された著者報告。

## 依存関係

- README記載の基本導入要件はPython 3.12以上とuv。TorchTitanでLinux GPU weight syncを使う場合はTorchStoreの追加導入が案内されている。

## 実行条件

- READMEのquick startは任意のRL loopへArtRLを組み込み、別terminalで `art-rl evolve --root ./exp` を実行する構成。TorchTitan、SkyRL、Tinker、veRL、TRL、OpenRLHF等との連携がREADMEに記載されている。個別例にはTinker API keyやGPU等の追加条件がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README例: `git clone https://github.com/facebookresearch/ArtRL.git && cd ArtRL`、`uv pip install -e ".[all]" && art-rl test smoke`。Pythonでは `from art_rl import ArtRL`、`ArtRL.open("./exp", seed_tasks="examples/quickstart_rewrite/tasks.jsonl")` でpoolを開き、sampleしたtaskを `pool.report(...)` で報告する。別terminalで `art-rl evolve --root ./exp` を実行する。

## 変更履歴

- 2026-12-26: 初回登録
