---
name: "dimensional-drawing"
genre: "coding-agent"
url: "https://github.com/enesozturk/dimensional-drawing"
repo: "enesozturk/dimensional-drawing"
license: "MIT"
stars: 2448
language: "HTML"
created: "2026-10-23"
updated: "2026-10-24"
forks: 180
open_issues: 5
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 17858
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134319093914169463"]
fetched_at: "2026-12-21T18:17:27.578639+00:00"
---

# dimensional-drawing

## 出来ること

- READMEによると、UIコンポーネントの構造を、余白・間隔・角丸・レイヤー・ビューポート上の配置などを示す1ページの技術図面にするエージェントスキル。内容やコピーは図面から除き、値を推測せず、不明な項目は[TBD]とする方針。物理物体も対象にできるとREADMEは説明している。

## 目的・背景

- Appleの寸法図を参考に、コンポーネントの構造を再現可能な仕様図として伝えることを目的にしている、とREADMEは説明している。

## 依存関係

- 図面作成スキルの依存関係はREADMEに明記されていない。モーション用のheadless rendererはPlaywright (Chromium) と ffmpegを使うと記載されている。

## 実行条件

- Claude Codeではリポジトリをcloneし、skills配下のスキルを ~/.claude/skills/ にコピーする手順がREADMEにある。Claude.ai / Claude desktopではスキルフォルダをzip化し、Settings → Capabilities → Skillsから追加する。その他のエージェントではskills CLIまたはSKILL.mdを参照させる方法が記載されている。headlessでモーションを描画する場合はNode 18以上とffmpegが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneする。2. Claude Codeでは `cp -r dimensional-drawing/skills/* ~/.claude/skills/` を実行する。その他のエージェントでは `npx skills add enesozturk/dimensional-drawing` を実行するか、SKILL.mdをエージェントに参照させる。3. 図面にしたいソース（リポジトリ内のファイル、Storybook story、URL、スクリーンショット等）を指定して、例として `Make a dimensional drawing of the Card component in src/components/Card.tsx` のように依頼する。

## 変更履歴

- 2026-12-22: 初回登録
