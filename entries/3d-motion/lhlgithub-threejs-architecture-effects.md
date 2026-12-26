---
name: "threejs-architecture-effects"
genre: "3d-motion"
url: "https://github.com/lhlGitHub/threejs-architecture-effects"
repo: "lhlGitHub/threejs-architecture-effects"
license: "MIT"
stars: 895
language: "TypeScript"
created: "2026-09-22"
updated: "2026-09-22"
forks: 95
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 66295
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/51mplicity/status/2124212578746352062"]
fetched_at: "2026-12-26T16:23:52.611161+00:00"
---

# threejs-architecture-effects

## 出来ること

- READMEによると、部材が組み上がる実際に操作可能なThree.js建築物を作成します。組み立て進捗を0〜1のタイムラインで再生・一時停止・スクラブでき、軌道操作、ズーム、細部確認用カメラを備えます。レンガ、木材、漆喰、瓦、石、青銅などのプロシージャル素材を扱います。

## 目的・背景

- Codex、Claude Code、Cursor向けのAgent Skillとして、組み立て演出のある中国建築のThree.jsサイトを作るための手順とスターターを提供します。README掲載の時計塔は作例で、歴史的復元を意図したものではありません。

## 依存関係

- README記載のスターターはVite、React、Three.jsを使用します。Agent Skillとして使う場合は対応するエージェントのskillsディレクトリへフォルダをコピーします。npmパッケージは各自のライセンスに従います。

## 実行条件

- スターターの実行にはNode.js 22.13以上、npm、WebGL2対応ブラウザが必要とREADMEに記載されています。READMEの例ではnpm ciの後にnpm run devを実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Agent Skillとして使う場合はリポジトリをcloneし、フォルダをエージェントのskillsディレクトリへコピーして新しいセッションを開始します。エージェントを使わずスターターを試す場合は、clone後にnode threejs-architecture-effects/scripts/scaffold.mjs ./my-buildingを実行し、生成先でnpm ci、npm run devの順に実行します。構築手順として、組み立て順の計画、完成形状の先行モデリング、各部材の開始時刻・所要時間・移動量の設定、素材の色・roughness・micro-heightの個別調整がREADMEに示されています。

## 変更履歴

- 2026-12-26: 初回登録
