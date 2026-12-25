---
name: "Motion Director"
genre: "3d-motion"
url: "https://github.com/sharbelxyz/motion-director"
flags: ["unverified"]
risk_notes: "Windowsは手動配置手順が記載されている。素材ごとのライセンスは credits.json に依存し、ブランド素材には別途権利確認が必要。"
repo: "sharbelxyz/motion-director"
stars: 100
forks: 23
open_issues: 0
size_kb: 111350
language: "HTML"
created: "2026-10-26"
updated: "2026-10-26"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 2
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136235724068491330"]
fetched_at: "2026-12-25T05:12:38.343926+00:00"
---

# Motion Director

## 出来ること

- ブランドの色・フォント・ロゴ・製品画面を使った10〜30秒の動画を生成する。266種類のモーショングラフィックスをBロールや透過オーバーレイとして出力する。透過出力はProRes 4444のMOV、CapCut向けにはグリーンバックのMP4を使用するとREADMEは説明している。

## 目的・背景

- Claude Code、Codex、Hermes Agentなど、SKILL.mdを読めるエージェントから動画制作を指示するためのスキル。ブランド情報を保存して再利用し、構成案の承認後にローカルでレンダリングする。READMEによれば、フレームごとに文字の切れや重なりを確認する。

## 依存関係

- Node.js 22以上、FFmpeg、HyperFrames 0.8.188とそのヘッドレスChrome。HyperFramesは初回にnpx経由で取得する。

## 実行条件

- macOS・Linuxにはインストーラーがあり、WindowsではNode.jsとFFmpegを導入してスキルを手動配置する。空き容量の目安は約2 GB。READMEではレンダリングはローカル実行で、クラウドAIキーを環境から除去すると説明している。有料AI機能を使う場合はMD_ALLOW_CLOUD=1を設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOS・Linuxでは公式READMEのインストールコマンドを確認して導入する。対象エージェントで「set up motion director」と指示し、サイトURL、編集ソフト、縦横比を指定する。初回の出力を確認し、以後は動画やオーバーレイの内容を指示する。Windowsでは skills/motion-director をエージェントのスキルフォルダーに配置する。

## 変更履歴

- 2026-12-25: 初回登録
