---
name: "Pixel2Motion"
genre: "coding-agent"
url: "https://github.com/nolangz/pixel2motion"
repo: "nolangz/pixel2motion"
license: "MIT"
stars: 2817
language: "Python"
created: "2026-06-12"
updated: "2026-12-10"
forks: 231
open_issues: 7
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 3911
archived: false
flags: ["unverified"]
risk_notes: "READMEの公開手順には「Add a LICENSE file before publishing if this repository should grant reuse rights.」とあります。測定メタデータのMIT表記とREADME内のこの記載が整合するか、READMEだけでは確認できません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/RealMarvelX/status/2134592395190636639"]
fetched_at: "2026-12-21T03:07:26.506771+00:00"
---

# Pixel2Motion

## 出来ること

- PNG・JPG・WebP・ロゴのスクリーンショットから、モーション向けのSVGを作成し、SVGアニメーション、HTMLデモ、GIFまたは動画プレビューを制作するCodex・Claude向けskillです。READMEは、SVGをmark・dot・wordmarkなどの個別要素として扱い、静的ベクターの確認後にモーションを作るワークフローを説明しています。

## 目的・背景

- ロゴのピクセル画像を、確認可能なベクター形状と再利用できるSVG構造に変換してからアニメーションを制作するためのプロジェクトです。READMEでは、形状の重ね合わせによる確認やモーションのQA用出力も説明しています。

## 依存関係

- 画像解析用にPillowとnumpy、ジオメトリおよびHTMLのレンダリングにChromeまたはChromium、決定的なフレームキャプチャとモーション連続性のQAにPlaywrightが必要とREADMEに記載されています。

## 実行条件

- Python 3.10以上。READMEは仮想環境を作成し、Pillow・numpy・Playwrightを導入した後、Playwright経由でChromiumをインストールする手順を示しています。Chromeの標準パスが異なる場合はCHROME_BINを設定します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `SKILL.md` と必要なreferenceを読む。2. `motion_spec.md` にbriefを書く。3. `scripts/render_overlay.py` でSVGと元画像の重ね合わせ・レンダリング・レポートを出力する。4. 必要なら `scripts/svg_path_audit.py` で曲線を監査する。5. `scripts/animate_svg_showcase.py` でSVGとCSSからHTMLを作る。6. `scripts/capture_motion_frames.py` で指定時刻のフレームを取得し、最終レンダーと比較する。7. draw-on、交差、マスク、handoffを含む場合は `scripts/probe_motion_continuity.py` で該当区間を確認する。各コマンド例と引数は公式READMEを参照してください。

## 変更履歴

- 2026-12-21: 初回登録
