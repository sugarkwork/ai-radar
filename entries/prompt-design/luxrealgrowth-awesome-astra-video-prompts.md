---
name: "Awesome Astra Video Prompts"
genre: "prompt-design"
url: "https://github.com/LuxRealGrowth/awesome-astra-video-prompts"
flags: ["unverified"]
risk_notes: "README記載のプロンプトや制作手順について、実用性・再現性は独立に確認していない。READMEは配布ライセンスをCC BY 4.0と表示しているが、LICENSEファイルとの照合は未実施。 GitHub APIでライセンスを確認できていません。"
repo: "LuxRealGrowth/awesome-astra-video-prompts"
stars: 23
forks: 2
open_issues: 0
size_kb: 4815
language: "Python"
created: "2026-09-07"
updated: "2026-09-10"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2134193182690676803"]
fetched_at: "2026-12-22T12:29:22.575633+00:00"
---

# Awesome Astra Video Prompts

## 出来ること

- 動画生成・編集に使うプロンプトを集めたリポジトリ。READMEでは、Astraがコードを書き、ツールを操作し、Remotion、HyperFrames、Blender、Seedance、HeyGen、ElevenLabs、ffmpegなどを使って動画を制作する構成を紹介している。README掲載プロンプトの一例は、RemotionとTypeScriptで3Dパルクールのモーションコンテを作り、MP4、編集可能なソース、ショット情報JSONなどを出力する手順を指定している。これらはREADMEの説明であり、機能や制作結果を独立に検証したものではない。

## 目的・背景

- 公開されたコミュニティ投稿のプロンプトを、作者へのクレジット付きで収集する。READMEによると、非公開のプロンプトやスキルは再構成せず、プレースホルダーとして扱う。

## 依存関係

- READMEのQuick Startは、Remotion Agent Skillsとして `npx -y skills@latest add remotion-dev/skills -g -y`、映像ショット用ライブラリとして `npx skills add Vincentwei1021/video-shotcraft` を案内している。利用するプロンプトに応じてRemotion、TypeScript、WebGLなどを使う例がある。各プロンプトの依存関係は個別に確認する必要がある。

## 実行条件

- READMEは、Quick Startのスキル導入後、掲載プロンプトをAstra、Claude Code、またはCodexに貼り付ける手順を示している。実行環境や各ツールの利用条件は、掲載プロンプトと使用ツールに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のコマンドでRemotion Agent Skillsを追加する。必要に応じてvideo-shotcraftも追加する。
2. READMEから利用したいプロンプトを選ぶ。
3. プロンプトをAstra、Claude Code、またはCodexに貼り付ける。

この手順はREADMEの記載に基づく。動作や再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録
