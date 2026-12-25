---
name: "ilogs — agentログの圧縮・分類・検索用Pythonパッケージ"
genre: "coding-agent"
url: "https://github.com/voyage-ai/ilogs"
repo: "voyage-ai/ilogs"
license: "Apache-2.0"
stars: 72
language: "Python"
created: "2026-12-02"
updated: "2026-12-25"
forks: 4
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 71530
archived: false
flags: ["unverified"]
risk_notes: "圧縮比・速度・分類性能・検索性能はREADME掲載の説明値で、独立した実測として確認していない。圧縮はLinux/macOS、Python 3.11以上とCコンパイラが必要。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/rS_alonewolf/status/2133204249127653565"]
fetched_at: "2026-12-25T19:49:45.480135+00:00"
---

# ilogs — agentログの圧縮・分類・検索用Pythonパッケージ

## 出来ること

- AIエージェントのログをLLMベースの方式でロスレス圧縮し、元のバイト列に復元するCLIとPython APIを提供する。ログの分類機能もあり、prompt injection、phishingなどのカテゴリで行を抽出できる。検索は初期段階の研究として紹介されている。

## 目的・背景

- エージェントの実行ログが大量に蓄積する状況を想定し、保管・監視・検索に役立てるプロジェクト。READMEでは開発初期と説明されている。

## 依存関係

- 圧縮にはPython 3.11以上とCコンパイラが必要。既定モデルと長尺向けモデルは初回利用時にダウンロードされる。

## 実行条件

- 圧縮・復元はLinuxまたはmacOSで、NVIDIA GPU（空き約12 GB）、Apple silicon MacのGPU、またはCPUで実行できるとREADMEにある。CPUは正確だが遅い。分類はLinuxまたはmacOSのCPUで実行でき、GPUは不要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install ilogs` の後、`ilogs app.log` で圧縮し、`ilogs --decompress app.log.ilog` で復元する。READMEのPython例は `ilogs.compress(open("app.log", "rb").read())` と `ilogs.decompress(blob)` の結果を比較している。分類は `ilogs classify messages.txt`。

## 変更履歴

- 2026-12-25: 初回登録
