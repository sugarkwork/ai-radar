---
name: "Muse UGC Skills"
genre: "video-gen"
url: "https://github.com/Frio99/muse-ugc-skills"
repo: "Frio99/muse-ugc-skills"
flags: ["unverified"]
risk_notes: "unverified。実用性・再現性は未確認。著者の避坑清単は主に室内で一人が商品を持ってスマホ撮影する場面を対象とする。屋外・複数人・非英語の口播などの検証範囲は不明。"
stars: 176
forks: 25
open_issues: 2
size_kb: 46
language: "Python"
created: "2026-12-05"
updated: "2026-12-05"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Cameronuw5t/status/2134833918503526878"]
fetched_at: "2026-12-21T08:19:12.309065+00:00"
---

# Muse UGC Skills

## 出来ること

- 台詞脚本から参考人物の選定、定妝母画像、絵コンテ、各カットの初期画像、Museでの動画生成・確認、編集までをAgentが段階的に案内する。人物写真から英語の画像生成プロンプトを逆算するSkillや、A-roll・B-roll用テンプレートも含む。

## 目的・背景

- 真人感のあるUGC広告やブランド動画の制作を支援する。著者は工程ごとの確認、途中再開、レビュー時の指摘のルール化を説明している。主な想定場面は室内の一人撮影。

## 依存関係

- 手動ではGemini Web/AppのNano Banana Pro、Museアカウント、CapCut等の編集ソフトを使用。比較画像作成にはffmpegを推奨。自動化では画像生成にGemini API Key、動画生成にDockerとmuse2api、編集にNode.js 22.15以上とHypitを使用するとREADMEは説明する。

## 実行条件

- READMEはClaude Code、Codex等でのSkills利用を案内する。手動が既定で、各工程をWeb上で進められる。自動化の鍵はローカルの ~/.muse-ugc/.env に保存し、会話やリポジトリに含めない。ライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add Frio99/muse-ugc-skills -g` で導入する。手動ならskills配下の2フォルダーをAgentのskillsディレクトリへコピーする。2. Agentに「我要做一条 UGC 视频」と伝える。3. 手動・自動を選び、台詞、参考写真、母画像、カット割り、初期画像、動画生成と確認、編集の順に進める。

## 変更履歴

- 2026-12-22: 初回登録
