---
name: "Keyframe Coach"
genre: "3d-motion"
url: "https://github.com/Guilherme-M-Mateus/keyframe-coach"
repo: "Guilherme-M-Mateus/keyframe-coach"
license: "MIT"
stars: 18
language: "Python"
created: "2026-10-20"
updated: "2026-10-21"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 5106
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・効果は作者の説明。比較結果はClaude Opus 5.5、同一モデルで各1回の実行であり、独立検証ではない。監査結果はヒントとして扱うようREADMEに記載。実用性・再現性は未確認（unverified）。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131494242916716701"]
fetched_at: "2026-12-27T14:51:25.695830+00:00"
---

# Keyframe Coach

## 出来ること

- Claude Code向けのBlenderアニメーションスキル。用途に応じてゲームエンジン、スタイル、ループ有無、in-placeかroot motionか、複数脚の歩容を確認し、フレーム単位のタイミング計画、主要ポーズのブロック、ブレイクダウン、弧・オーバーラップ・フォロースルー・イージングの調整を案内するとREADMEに記載。四足歩行・トロット・ギャロップ、昆虫の三脚歩行、クモの四脚歩行ガイドを含む。読み取り専用監査スクリプトはループ継ぎ目、接地中の足滑り、床との貫通・浮き、クォータニオン反転、エンジンが落とすスケールキー等を検査する。監査結果はヒントであり判定そのものではないとREADMEに注意書きがある。

## 目的・背景

- ゲーム向けのアニメーション原則を使い、Blenderで計画・ポーズ作成・調整・監査・結果確認・エンジン向け書き出しを行うワークフローをClaude Codeに与える。作者の比較では、単一モデルで各条件1回の実行において、ステージングや参照との一致、ループ・接地の正しさが改善した一方、ターン数が約1.5〜3倍となり、人間のアニメーターによる歩幅や足先の動きには及ばないと説明されている。これは作者報告で、ベンチマークや独立実測ではない。

## 依存関係

- Claude Codeが必要。ライブBlender連携は任意で、公式MCP for Blenderアドオンとコネクタを使用する。接続されていない場合はヘッドレス実行に切り替わる。READMEにはアドオン導入コマンド `uvx mcp-for-blender install-addon` が掲載されている。

## 実行条件

- Blender 4.2以降（READMEでは5.2でテストしたと記載）。ヘッドレス実行では `blender` コマンドがPATH上に必要。ライブ実行ではBlender側でMCPアドオンを有効化してMCPサーバーを起動し、Claude Codeにblender MCPサーバーを追加する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `claude plugin install keyframe-coach --marketplace Guilherme-M-Mateus/keyframe-coach` でプラグインを導入する。2. Claude Codeで `/keyframe-coach Make a run cycle for the wolf rig, root motion, exported for Unreal.` のように依頼する。3. 監査する場合はBlender内で `scripts/audit.py` を実行し、例として `audit("Armature", engine="unity", loop=True, feet=["foot.L", "foot.R"])` を呼び出す。

## 変更履歴

- 2026-12-27: 初回登録
