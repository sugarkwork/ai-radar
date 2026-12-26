---
name: "create-logo-motion"
genre: "coding-agent"
url: "https://github.com/W-Boat/create-logo-motion"
repo: "W-Boat/create-logo-motion"
license: "MIT"
stars: 2
language: "Python"
created: "2026-12-10"
updated: "2026-12-10"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 1346
archived: false
flags: ["unverified"]
risk_notes: "4K・120fpsなどの出力仕様はREADMEの記載。実用性と再現性は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/CY160909/status/2133021795217465502"]
fetched_at: "2026-12-26T05:55:08.706593+00:00"
---

# create-logo-motion

## 出来ること

- Codex向けSkillとして、ImageGenによるロゴ案の探索、編集可能なSVGの再構築、逐フレームレンダリング、ソース一式の納品をつなぐ制作手順を提供する。READMEでは、プレビューを1920×1080・60fps、高品質マスターを3840×2160・120fpsのMP4として記載。SVGと透明PNGの出力も説明されている。これらはREADMEに記載された仕様であり、出力の実測確認はしていない。

## 目的・背景

- ロゴ制作で発生するコンセプト画像からベクター化、アニメーション化、保守可能なソースへの引き継ぎを、一連の工程として扱う。各段階から個別に作業を始められ、後工程だけを調整する場合は既存パラメータを使う構成と説明されている。

## 依存関係

- README記載の環境・依存はPython 3.10以上、Cairo動的ライブラリ（例のレンダリングでcairocffiを使用）、FFmpeg（MP4エンコード。例ではlibx264）。例の依存パッケージはBoatylabサンプル工程のrequirements.txtから導入する手順が示されている。

## 実行条件

- CodexのユーザーSkillディレクトリにSKILL.mdを含むフォルダを配置し、次の対話で`$create-logo-motion`を呼び出す手順。READMEはWindows、macOS、Linuxの配置先を案内し、CODEX_HOMEを設定している場合はその配下を使うとしている。サンプル工程の実行例はPythonとFFmpeg等の環境が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをCodexのSkillディレクトリへ配置し、次の対話で`$create-logo-motion`を指定する。ブランド説明や画像、既存SVG・工程を入力として依頼できる。Boatylabサンプルは`python -m pip install -r requirements.txt`の後、`python render.py --preview --output output/preview.mp4`でプレビュー、`python render.py --output output/master-4k120.mp4`でマスターを出力する例が掲載されている。

## 変更履歴

- 2026-12-26: 初回登録
