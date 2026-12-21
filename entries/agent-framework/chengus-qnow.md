---
name: "Qnow"
genre: "agent-framework"
url: "https://github.com/chengus/Qnow"
repo: "chengus/Qnow"
license: "unknown"
stars: 4
language: "Python"
created: "2026-12-09"
updated: "2026-12-11"
forks: 0
open_issues: 0
commits_30d: 22
commit_cadence: "daily"
commits_90d: 22
size_kb: 2336
archived: false
flags: ["unverified"]
risk_notes: "README記載の性能値・改善効果は作者の報告であり、独立検証していない。対象版のライセンスはGitHub API上で不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/ai_hakase_/status/2134772839756542234"]
fetched_at: "2026-12-21T01:40:14.922499+00:00"
---

# Qnow

## 出来ること

- READMEによると、Apple Silicon上でMoEモデルの非アクティブな専門家重みとPLE n-gram行をNVMe SSDから読み込み、設定可能な常駐RAM予算で推論する。CLI実行、TUIによるルーティング・キャッシュ・SSD読み込み状況の表示、JSONLトレース記録、OpenAI互換ローカルサーバーを案内している。性能値はREADME作者の測定報告。

## 目的・背景

- READMEは、16 GBのM1 Proで大規模MoEチェックポイントを限られた常駐RAM予算内で動かすことを掲げ、学習型エビクション、先読み、Live MTP、C++のpreadvスロットバンクなどの改善を説明している。これらの性能・改善効果はREADME内の作者報告である。

## 依存関係

- READMEに記載された要件はApple Silicon/macOS、Apple clang++、uv、MLX。初回にはC++拡張をビルドし、グラフルーティングの初回ビルドにはApple Clang、nanobind、インストール済みMLXヘッダーが必要とされる。

## 実行条件

- READMEのベンチマーク条件は16 GB統合メモリ、14コアGPUのM1 Pro。モデルはunsloth/Qwen4-35B-A3B-MLX-4bitで、READMEは約33 GiBのチェックポイントと説明する。推奨RAM予算例は6G、8G、10G。別のApple Silicon機種や環境での性能はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `uv sync`、`uv run python scripts/phase1/repack_experts.py` の順に一度だけセットアップと専門家重み再配置を実行する。続けて `uv run qnow run "Write a concise Python LRU cache." --ram-budget 8G` でプロンプトを実行する。サーバーは `uv run qnow serve --ram-budget 8G --port 8080`。実用性・再現性は独立確認していない。

## 変更履歴

- 2026-12-21: 初回登録
