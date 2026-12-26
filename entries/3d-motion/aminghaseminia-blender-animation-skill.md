---
name: "Blender Animation Skills for AI Agents"
genre: "3d-motion"
url: "https://github.com/aminghaseminia/blender-animation-skill"
flags: ["unverified"]
risk_notes: "機能説明はリポジトリ作者の記述。実用性・再現性は独立確認していない。"
repo: "aminghaseminia/blender-animation-skill"
stars: 10
forks: 3
open_issues: 0
size_kb: 108
language: "Python"
created: "2026-11-11"
updated: "2026-11-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/leolindaily/status/2132336231996608909"]
fetched_at: "2026-12-26T22:21:29.736365+00:00"
---

# Blender Animation Skills for AI Agents

## 出来ること

- READMEでは、制作内容に応じてBlender、Remotion、Manimを選び、プレビューのレンダリング、フレーム確認、修正、動画検証、編集可能なプロジェクトの納品まで進めるエージェント向けスキル群と説明されている。内訳はmotion-studio、blender-animation、remotion-motion-graphics、manim-animation、motion-design、video-compositionの6種。blender-animationはシーン、マテリアル、照明、カメラ、Geometry Nodes、パーティクル、EEVEE/Cyclesを扱うとREADMEに記載。これらは作者の説明であり、実動作は未確認。

## 目的・背景

- READMEは、レンダー処理の終了コードだけで結果を確認しないこと、依頼に合わないツールへ制作を固定すること、再現可能なストーリーボードやプレビュー・確認手順がないことを課題として挙げ、制作工程と確認手順を提供する目的を説明している。

## 依存関係

- README記載のツール要件は、Python 3.9以上（doctorおよび補助スクリプト）、Blender 3.6以上または4.x（3D）、Node.js 20/22 LTS（Remotion）、FFmpeg 5以上または8（動画出力、H.264にはlibx264が必要）。Manim用のuvと、MathTexを使う場合のTeX LiveまたはMiKTeXは任意。

## 実行条件

- READMEの導入例はmacOS/Linuxでinstall.sh、WindowsでPowerShellのCopy-Itemを使用する方法と、手動コピーを案内している。OpenCode、Claude Code、Codex/generic、Cursor/Copilot向けの配置先も記載。Blender内でbpyを実行する旨があり、READMEではBlender 3.6以上または4.xを要件としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのmacOS/Linux向け例は、リポジトリをcloneしてディレクトリへ移動し、`./install.sh`を実行する方法。配置先を指定する場合は`./install.sh --target <配置先>`。導入後にエージェントを再起動するか新しいセッションを開始する。実行例として、`python3 skills/motion-studio/scripts/doctor.py`による環境確認も記載されている。

## 変更履歴

- 2026-12-26: 初回登録
