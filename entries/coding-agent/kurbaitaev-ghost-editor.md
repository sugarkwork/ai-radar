---
name: "ghost-editor"
genre: "coding-agent"
url: "https://github.com/kurbaitaev/ghost-editor"
repo: "kurbaitaev/ghost-editor"
license: "MIT"
language: "Python"
created: "2026-09-24"
updated: "2026-12-21"
forks: 273
open_issues: 9
commit_cadence: "weekly"
size_kb: 47666
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は19個のスキルがショット作成、キャラクター造形、セット構築、アニメーション等を行うと述べる。一方、対象リポジトリREADMEは話者動画をリールへ編集する機能を説明し、投稿記載のアニメーション制作機能を確認できない。 元投稿は19個のスキルで脚本からキャラクター造形・アニメーションまで行うと説明していますが、対象リポジトリのREADMEは、話者の動画を縦型リールに編集するスキルとして説明しています。元投稿のアニメーション機能はこのリポジトリのREADMEでは確認できません。README記載の機能・性能は独立検証していません。"
stars: 1566
commits_30d: 10
commits_90d: 19
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Y0urDumble/status/2136159544203939858"]
fetched_at: "2026-12-24T21:34:32.398600+00:00"
---

# ghost-editor

## 出来ること

- READMEによると、スマートフォンで撮影した話者動画を1080×1920のリールに編集し、単語単位のタイミング付き字幕やモーショングラフィックスを加えます。README記載のスタイルは21種類です。

## 目的・背景

- 話者の撮り直しや間を含む素材から、完成した短尺リールを作る動画編集用スキルとして説明されています。作者は自身の制作例と処理時間を掲載していますが、独立した実測ではありません。

## 依存関係

- READMEではインストール時にffmpeg、Node、Python、Whisper、OpenCVをセットアップするとしています。B-roll確認には無料のGemini APIキーが必要で、確認対象フレームがGoogleへ送信されます。説明動画のナレーターにはElevenLabsキーが必要です。

## 実行条件

- READMEは、Claude Codeと有料Claudeプラン、Apple silicon搭載Macを推奨条件として記載しています。Windows 10/11はコミュニティ移植で、v0.3.0以降はWindows上で実行確認されていないとのことです。LinuxとIntel Macは未検証と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、Claude CodeまたはCodexからリポジトリを指定のスキルディレクトリへcloneし、`docs/INSTALL.md`に従って導入します。導入後、新しいセッションで編集対象の動画とスタイルを指定します。

## 変更履歴

- 2026-12-24: 初回登録
