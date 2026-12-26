---
name: "ts23d"
genre: "coding-agent"
url: "https://github.com/developerz-ai/ts23d"
flags: ["unverified"]
risk_notes: "機能・手順は公式READMEの記述に基づく。実機での実行や再現性は未確認。"
repo: "developerz-ai/ts23d"
stars: 5
forks: 2
open_issues: 0
size_kb: 259551
language: "TypeScript"
created: "2026-10-26"
updated: "2026-12-26"
archived: false
license: "MIT"
commits_30d: 43
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132430402916958249"]
fetched_at: "2026-12-26T18:43:22.830157+00:00"
---

# ts23d

## 出来ること

- TypeScriptのレシピからゲーム向けGLBを生成し、パーツ名、LOD、接触シート、QA結果を出力するツール。READMEではCPU上で動作し、GPU・クレジット・外部サービスを必要としないと説明している。

## 目的・背景

- READMEでは、コーディングエージェントがレシピを編集・再ビルドし、画像とQA結果を確認しながら3Dアセットを反復制作する用途を示している。寸法のある小物、家具、機械、乗り物、建物などを対象例として挙げ、写実的な人物・動物や布シミュレーションは用途外としている。

## 依存関係

- READMEの導入例はBun 1.5.0以上とnpmパッケージ`@developerz.ai/ts23d`を使用する。`npm install`も可能だが、CLIの実行にはBunが必要と記載。

## 実行条件

- READMEによるとCPUで実行でき、GPU、クレジット、サービスは不要。CLIはBunをPATH上で利用できる環境で実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Bun 1.5.0以上の環境で`bun add @developerz.ai/ts23d`を実行し、`bun run t3d build node_modules/@developerz.ai/ts23d/recipes/water_tower/water_tower.ts`で同梱レシピをビルドする。READMEでは出力先の`out/water_tower/hero.png`と同じ場所にGLB、6方向の接触シート、manifestが生成されるとしている。

## 変更履歴

- 2026-12-26: 初回登録
