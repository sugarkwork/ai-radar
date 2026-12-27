---
name: "Co-Evolution"
genre: "other"
url: "https://github.com/wrong-nebula/coevolution"
repo: "wrong-nebula/coevolution"
license: "Apache-2.0"
stars: 123
language: "Python"
created: "2026-11-30"
updated: "2026-12-09"
forks: 9
open_issues: 1
commits_30d: 32
commit_cadence: "daily"
commits_90d: 32
size_kb: 46023
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・性能値は作者の説明で、独立した実測や再現確認はしていない。添付READMEの末尾が途中で切れており、依存関係と全実行条件は確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131350791164187050"]
fetched_at: "2026-12-27T17:42:24.022278+00:00"
---

# Co-Evolution

## 出来ること

- READMEによると、校正済み複数視点、ブロックアウトGLB、アセット領域を入力し、形状の更新や構造監査を行うPythonシステム。Blender 5.xのwatertightな.blend素材をMarsoへ渡し、4K PBRマップ、.blend、.glbを出力するCLI手順も掲載されている。

## 目的・背景

- READMEは、複数視点のペイントと形状を反復して更新し、カメラ計画、深度・法線、UV生成、物理監査を組み合わせる構成として説明している。

## 依存関係

- READMEにはMapAnything、InstanceRecon、SAM 3、manifold3d、CoACD、MuJoCo、xatlas等の構成要素が記載されている。完全な依存一覧は添付READMEの範囲では確認できない。

## 実行条件

- README記載の例はPython 3系のCLIを使用し、Stage 3の手順はBlender 5.x向け。MapAnythingのセットアップ例には約6.5 GBの重み取得が記されている。全OS・ハードウェア条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`pip install -r requirements.txt`の後に`python3 coevolution/cli.py doctor`を実行する。Stage 3では`stage2-audit`で.blendを監査し、`marso-handoff --blend <stage2_asset.blend> --out-dir <out_dir>/stage3_4k --prompt "<material craft description>" --dry-run`で事前確認する。これらはREADME記載の手順であり、実行結果は独立確認していない。

## 変更履歴

- 2026-12-27: 初回登録
