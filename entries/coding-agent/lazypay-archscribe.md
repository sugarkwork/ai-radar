---
name: "Archscribe"
genre: "coding-agent"
url: "https://github.com/lazypay/Archscribe"
repo: "lazypay/Archscribe"
license: "MIT"
stars: 403
language: "Python"
created: "2026-06-27"
updated: "2026-07-15"
forks: 26
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 51954
archived: false
flags: []
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2134592395190636639"]
fetched_at: "2026-12-21T03:11:55.649182+00:00"
---

# Archscribe

## 出来ること

- Codex / Claude向けスキルとローカルレンダラーで、手描き風の技術図を作成する。READMEはpanorama・swimlane・graphの3レイアウト、default・paperの2スタイル、複数のアニメーションプリセットを案内し、JSON設定からExcalidraw、PNG、GIF、MP4などを出力できると説明している。これらの機能説明はREADMEに記載されたもので、独立した動作検証結果ではない。

## 目的・背景

- 記事やシステム、ワークフローの説明用に、編集可能なExcalidrawソース、静止画プレビュー、アニメーションを生成することを目的とする。READMEではブラウザー描画にrough.jsと無頭Chromiumを使い、Pillow描画を代替として案内している。

## 依存関係

- READMEの手順ではPython 3.9以上とrequirements.txtを使う。ブラウザー描画を使う場合はrequirements-browser.txtとPlaywrightのChromium導入が必要とされ、未導入時はPillowへフォールバックするとREADMEに記載されている。ffmpeg等の追加条件はREADME本文の確認範囲では確定できない。

## 実行条件

- README記載のクイックスタートは、リポジトリをcloneし、requirements.txtをインストールしてから、scripts/render_animated_diagram.pyにspec、出力先、ベース名を渡して実行する手順。例では--verifyと--checkも指定する。Codexスキルとして使う場合はフォルダーを~/.codex/skills/archscribeへ配置する案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`git clone https://github.com/lazypay/Archscribe.git`、`cd Archscribe`、`python3 -m pip install -r requirements.txt`を実行し、`python3 -X utf8 scripts/render_animated_diagram.py --spec assets/default-spec.json --outdir outputs --basename sample --verify --check`を実行する。READMEに記載された手順であり、この確認では実行していない。

## 変更履歴

- 2026-12-21: 初回登録
