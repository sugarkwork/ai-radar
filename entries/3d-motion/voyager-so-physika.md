---
name: "Physika"
genre: "3d-motion"
url: "https://github.com/voyager-so/physika"
repo: "voyager-so/physika"
license: "unknown"
stars: 609
language: "C++"
created: "2026-12-16"
updated: "2026-12-20"
forks: 43
open_issues: 2
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 7449
archived: false
flags: ["unverified"]
risk_notes: "READMEのライセンス表示は engine が MIT または Apache-2.0、Blender add-on が GPL-3.0 としている一方、取得済みのリポジトリAPI情報ではライセンスが unknown。対象版の実際の利用条件は未確定。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/nagi_aiwatch/status/2134851976714432871"]
fetched_at: "2026-12-21T22:01:50.481439+00:00"
---

# Physika

## 出来ること

- READMEによると、PhysikaはAIエージェント向けの物理エンジンで、BlenderまたはPythonから液体・剛体・破砕をシミュレーションし、Blender Clothをベイクできる。煙と火はPreviewと記載されている。Pythonではシーンを作成してベイクし、USD、Alembic、glTF、VATなどへ出力する手順が例示されている。これらの機能と出力例はREADMEの説明であり、独立した動作確認はしていない。

## 目的・背景

- Blenderを起点に、AIエージェントが利用できる物理シミュレーション手段を提供することをREADMEは目的として掲げている。

## 依存関係

- READMEに記載された条件では、BlenderワークフローにBlender 4.5以上が必要。ガスと液体にはMetalまたはVulkanが必要とされ、小規模なBlender Cloth importはCPUでも実行可能と説明されている。Python利用では `physika[usd]` がUSD向けとして案内されている。

## 実行条件

- READMEはmacOS、Linux、Windowsを掲げている。Blenderから使う場合はBlender 4.5以上。ガスと液体にはMetalまたはVulkanが必要と記載されている。実行環境での互換性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、Blenderのバックグラウンド実行で `blender -b --disable-autoexec --python-exit-code 1 -P examples/run.py -- tower-split physika --tiny` を実行する。Blenderへの導入手順として `uvx physika install-blender`、続けて `uvx physika doctor --json` も掲載されている。Python単体の例では `import physika as pk`、`scene = pk.Scene()`、`take = scene.bake("shot.vsim", frames=48)` の形でベイクし、`take.inspect()` で確認する。手順はいずれもREADME掲載内容で、実用・再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録
