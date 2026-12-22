---
name: "sprite-in-the-round"
genre: "3d-motion"
url: "https://github.com/SoAp9035/sprite-in-the-round"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。単一画像からの隠れた面の補完はエージェントの推定に依存する。投稿にあるレイヤー編集時の同時更新はREADMEでは明示されていない。"
repo: "SoAp9035/sprite-in-the-round"
stars: 16
forks: 0
open_issues: 0
size_kb: 11712
language: "Python"
created: "2026-11-22"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 13
commits_90d: 13
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134861419434868957"]
fetched_at: "2026-12-21T08:33:20.772894+00:00"
---

# sprite-in-the-round

## 出来ること

- AIエージェントが複数方向の画像や単一スプライトから水平レイヤーを構築する。READMEによるとGLB・OBJ、編集用PNGスライスシート、PNGプレビュー、オフラインHTMLビューアーを出力できる。ゲーム用には方向別スプライトシートの生成や実行時のレイヤー描画も案内されている。

## 目的・背景

- ピクセルアートの形状と色を水平スライスとして編集し、3Dモデルや2Dゲーム用素材に利用する。単一画像では奥行きと見えない面を推定するため、複数視点の入力が参考になる。

## 依存関係

- Python 3.9以上、NumPy、Pillow。グリッド復元にはSciPyとheadless OpenCVも必要。uvでスクリプトの依存関係を管理する手順がある。全リポジトリをSkills CLIで導入する場合はNode.js 22.20以上。

## 実行条件

- SKILL.mdを読み込めるAIエージェントを使用する。画像を確認できるエージェントが推奨されている。READMEの手動導入例はBash形式。Claude Codeでは配置先の.agentsを.claudeに変更できる。MITライセンス。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- プロジェクト内の .agents/skills/sprite-in-the-round に公式リポジトリを sparse clone し、assets references scripts を取得する。配置先を SKILL として uv run "$SKILL/scripts/pixel_grid.py" --help と uv run "$SKILL/scripts/stack.py" --help で導入を確認する。画像をエージェントに添付し、必要なGLBや方向別スプライトを指定する。

## 変更履歴

- 2026-12-22: 初回登録
