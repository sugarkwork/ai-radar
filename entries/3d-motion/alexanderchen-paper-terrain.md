---
name: "Paper Terrain"
genre: "3d-motion"
url: "https://github.com/alexanderchen/paper-terrain"
repo: "alexanderchen/paper-terrain"
license: "MIT"
stars: 150
language: "JavaScript"
created: "2026-12-02"
updated: "2026-12-10"
forks: 18
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 386936
archived: false
flags: ["unverified"]
risk_notes: "READMEの末尾が入力資料で途切れており、依存ライブラリやライセンスの説明全体は確認できない。記載された手順・機能の実用性は独立検証していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130829863728951670"]
fetched_at: "2026-12-28T06:47:53.860380+00:00"
---

# Paper Terrain

## 出来ること

- 歴史地図と地形データを使った3D地形を閲覧できる。READMEによると、28地点を列または俯瞰グリッドで表示し、歴史地図の版を切り替え、ガイド付きフライトを再生できる。ブラウザーからランドマークやアスペクト比を選び、MP4を書き出せる。付属Agent Skillで新しい地点を生成する手順も案内されている。

## 目的・背景

- 公開データを使い、歴史地図を3Dで探索するオープンソースの地図ビューアーとAgent Skillとして紹介されている。地図・標高データにはUSGSのHTMC、US Topo、3DEPを挙げている。

## 依存関係

- ローカル起動にはNode.js v18以上が必要とREADMEに記載。READMEはnpm install、pip install、APIキーが不要と述べている。その他の依存関係は提供されたREADME抜粋から確認できない。

## 実行条件

- Node.js v18以上で、README記載のstudio.mjs起動コマンドを実行し、ブラウザーでローカルサーバーを開く。CLIでの一括書き出し例は、全地点を1440p・1:1でMP4化する設定。実際の環境での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで `node skills/paper-terrain/scripts/studio.mjs --places-dir docs/places --default westport-ma --port 4173` を実行し、ブラウザーで表示されたローカルURLを開く。CLI一括書き出しは `node skills/paper-terrain/scripts/batch_export.mjs --all --out renders --aspect 1:1 --res 1440`。

## 変更履歴

- 2026-12-28: 初回登録
