---
name: "Motion Design"
genre: "video-gen"
url: "https://github.com/cth9191/motion-design"
flags: ["unverified"]
risk_notes: "提示されたREADME本文ではライセンスを確認できず、リポジトリのライセンス情報もunknown。利用条件は不明。提示されたREADME本文は途中で終わっており、後半の記載は確認できていない。 GitHub APIでライセンスを確認できていません。"
repo: "cth9191/motion-design"
stars: 309
forks: 27
open_issues: 3
size_kb: 2148
language: "HTML"
created: "2026-09-04"
updated: "2026-09-06"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135830804446294079"]
fetched_at: "2026-12-24T04:20:43.580220+00:00"
---

# Motion Design

## 出来ること

- READMEによると、商品・ウェブサイト・アイデアを題材に、10種類のモーションスタイル例を参考にした動画生成用プロンプトを作成し、Higgsfield MCP経由で動画生成できる。CodexとClaude Code向けの共有スキルを提供する。ギャラリーではスタイル例と元プロンプトを確認できる。

## 目的・背景

- 製品紹介やローンチ動画などの見た目と動きを、既存のスタイル例から選んで構成するためのスキルとしてREADMEで説明されている。例示される動画はパッケージによる新規生成結果ではなく、Higgsfieldのソース例と記載されている。

## 依存関係

- 動画生成にはHiggsfield MCPと、生成に必要なモデルアクセスおよびクレジットまたは適用可能な利用枠が必要とREADMEに記載。CodexまたはClaude Codeにスキルを導入する。

## 実行条件

- READMEはCodexとClaude Codeを対象としている。ギャラリーの閲覧とプロンプト案の作成はHiggsfield接続前でも可能と記載されている。生成にはHiggsfieldアカウントの接続が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CodexではREADME記載のskill-installer手順で skills/motion-design を導入する。Claude Codeではリポジトリ内の skills/motion-design を ~/.claude/skills/motion-design にコピーする。続いてHiggsfieldを接続し、Codexで $motion-design、Claude Codeで /motion-design を実行して依頼内容を入力する。生成前に完全なプロンプトを確認するよう依頼できる。

## 変更履歴

- 2026-12-24: 初回登録
