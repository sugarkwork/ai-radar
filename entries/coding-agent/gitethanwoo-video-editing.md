---
name: "Video Editing Skills"
genre: "coding-agent"
url: "https://github.com/gitethanwoo/video-editing"
repo: "gitethanwoo/video-editing"
license: "MIT"
stars: 9
language: "Python"
created: "2026-07-24"
updated: "2026-12-02"
forks: 2
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 158
archived: false
flags: ["unverified"]
risk_notes: "READMEは機能と要件を説明していますが、記載された効果や品質ゲートの実用性は独立検証されていません。Remotion starterはRemotion独自のライセンス条件に従い、商用利用前にNOTICE.mdの確認が必要です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/_made_by_joy/status/2131753438178599232"]
fetched_at: "2026-12-27T10:07:26.914428+00:00"
---

# Video Editing Skills

## 出来ること

- READMEでは、動画のショット境界、黒画面、静かな区間、音量、ビート、動き、字幕、任意のOCRなどの証拠を調べるスキル、発話に合わせたB-rollの計画・配置と出典管理、FFmpegのレンダー計画実行、Remotionによる映像・透過オーバーレイ制作、出力の品質検査を案内しています。スキルは分析・素材調達・制作を分けて構成されています。

## 目的・背景

- 参照動画から証拠と応用可能な編集原則を整理し、B-rollの選択には出典と承認状態を保持し、レンダリングは決定的な手順で検証する構成だとREADMEは説明しています。

## 依存関係

- 解析スクリプトにはPython 3.11以上、FFmpeg/FFprobe、uvが必要です。Remotionのモーショングラフィックス・スターターにはNode.jsとnpmが必要で、現行skills CLI経由のインストールにはNode.js 22.20以上が必要と記載されています。Gemini APIキー、Tesseract、mlx-whisper、yt-dlp、ブラウザー、agent-browser、elevenlabs CLIは、それぞれ該当する任意機能を使う場合に限り必要です。

## 実行条件

- 全スキルの一覧は `npx skills add gitethanwoo/video-editing --list`、全スキルの導入は `npx skills add gitethanwoo/video-editing` とREADMEに記載されています。個別導入は `npx skills add gitethanwoo/video-editing --skill <skill-name>` 形式です。Remotion starterには独自のライセンス条件があり、商用利用前にNOTICE.mdを確認するよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstall手順に従い、まず `npx skills add gitethanwoo/video-editing --list` で利用可能なスキルを確認し、必要なスキルを個別または一括で導入します。解析やレンダリングには各機能の要件を満たした環境を用意してください。

## 変更履歴

- 2026-12-27: 初回登録
