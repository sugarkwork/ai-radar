---
name: "Code2Image Master"
genre: "coding-agent"
url: "https://github.com/Correr-Zhou/code2image-master"
repo: "Correr-Zhou/code2image-master"
stars: 284
forks: 19
open_issues: 1
size_kb: 89462
language: "TypeScript"
created: "2026-12-14"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2136568001109623249"]
fetched_at: "2026-12-26T03:36:42.990816+00:00"
---

# Code2Image Master

## 出来ること

- コーディングエージェントにアイデアから編集可能なアートワークを作らせるSkill。READMEでは101のスタイル、61のツールと技法、31のフォント、8言語を挙げ、Fine art、グラフィックデザイン、科学可視化、3Dシーンを対象としている。ブラウザのWorkbenchではテキスト編集、レイヤー移動、パラメータ調整、キャンバス上の注釈、PNGまたはソース一式の書き出しができると説明されている。

## 目的・背景

- 描画エージェントが作成した作品を、独立したレビューエージェントが確認し、修正・再描画する流れをREADMEで紹介。3Dカメラ角度の検討や逆運動学によるポーズ計算など、計算を使って画像を構成する用途も掲げている。これらはREADME記載の機能説明であり、個別環境での動作を独立検証した結果ではない。

## 依存関係

- 手動導入ではGit、Node.js 22以降、npmが必要とREADMEに記載。Skillのruntime依存関係は `npm --prefix runtime ci --omit=dev` で導入する手順。

## 実行条件

- READMEの手動導入手順は、リポジトリをcloneし、runtime依存関係を導入した後、Codexでは `~/.agents/skills`、Claude Codeでは `~/.claude/skills` にSkillを登録する構成。インストール確認として `node scripts/c2i.mjs styles show graphite` を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従ってSkillを導入し、エージェントに `Use Code2Image Master to draw a watercolor of a red mailbox in the snow.` のような依頼を渡す。Workbenchを使う場合は、完成作品を開いてテキストやレイヤー、登録済みパラメータを編集し、Updateでプレビューを再生成する。

## 変更履歴

- 2026-12-26: 初回登録
