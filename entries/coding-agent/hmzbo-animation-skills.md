---
name: "animation-skills"
genre: "coding-agent"
url: "https://github.com/Hmzbo/animation-skills"
repo: "Hmzbo/animation-skills"
license: "MIT"
stars: 17
language: "Python"
created: "2026-08-22"
updated: "2026-10-08"
forks: 4
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 107
archived: false
flags: ["unverified"]
risk_notes: "READMEではsource-availableのRemotionにRemotion License、proprietary-freeのGSAPにGSAP Standard License（競業避止条項あり）が適用されると説明している。各スキルのライセンス条件を確認して利用すること。READMEの記述だけでは各スキルの実用性や再現性は確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/awe0_io/status/2136060302622122489"]
fetched_at: "2026-12-24T15:27:40.596486+00:00"
---

# animation-skills

## 出来ること

- READMEでは、Manimによる数理・物理・CS解説動画、Motion CanvasによるTypeScript解説動画やアニメーショングラフ、Three.jsによるGPU 3D、wgpuによるGPUシェーダー、RemotionによるReact動画、GSAPによるWeb UIモーションの6スキルを案内している。README上で完全な内容として説明されているのはManimで、他のスキルはスタブと記載されている。

## 目的・背景

- AIコーディングエージェントにアニメーション制作の手順を与え、コードからアニメーションを作成しMP4にレンダリングするためのスキル集。元の単一スキル「manim-animator」を拡張したモノレポと説明されている。

## 依存関係

- 推奨導入方法はskills CLIを使う方法で、READMEの例ではnpxを使用する。手動導入にはPythonスクリプトを使う方法も記載されている。共有レンダーバックエンドとしてffmpegのエンコード・フレームレビュー手順を案内している。

## 実行条件

- skills CLIはOpenCode、Claude Code、またはagentskillsクライアント向けの配置先を自動検出するとREADMEに記載。手動導入では配置先を指定する。検証例としてリポジトリのcheck.pyとManimスキルのpreflight.pyが案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- skills CLIで全スキルを導入する例は `npx skills add Hmzbo/animation-skills`。Manimだけなら `npx skills add Hmzbo/animation-skills -s manim`。導入前に一覧を見る例は `npx skills add Hmzbo/animation-skills -l`。READMEには手動導入として `python scripts/install.py --all --target ~/.claude/skills` も記載されている。

## 変更履歴

- 2026-12-24: 初回登録
