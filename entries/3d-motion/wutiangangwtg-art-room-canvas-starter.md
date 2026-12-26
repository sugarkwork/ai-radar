---
name: "Room Canvas · 空间画布"
genre: "3d-motion"
url: "https://github.com/wutiangangwtg-art/room-canvas-starter"
repo: "wutiangangwtg-art/room-canvas-starter"
license: "unknown"
stars: 152
language: "JavaScript"
created: "2026-12-14"
updated: "2026-12-25"
forks: 26
open_issues: 0
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 16
size_kb: 12944
archived: false
flags: ["unverified"]
risk_notes: "README記載の実行条件はNode.js 22以上、WebGL 2対応ブラウザー。精緻化にはBlender 4.5が必要。ライセンスはREADMEに記載がなく、APIの計測値もunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2133019289737138273"]
fetched_at: "2026-12-26T05:56:22.166026+00:00"
---

# Room Canvas · 空间画布

## 出来ること

- 自分の間取りを使って、壁塗装・床材・収納扉の仕上げや家具配置を試し、同じ視点から比較できる。昼光と照明の違いも確認できるとREADMEは説明している。材質をブランド、色番号、名前で探す機能も記載されている。

## 目的・背景

- 実際の部屋に入居する前に、間取り上で仕上げや家具の組み合わせを試すためのプロジェクト。READMEには、画像を共有する前に氏名・住所・電話番号・QRコードを隠すよう案内がある。

## 依存関係

- README記載ではNode.js 22以上を使用し、起動前に `npm ci --ignore-scripts` を実行する。精緻化機能にはBlender 4.5が必要。

## 実行条件

- WebGL 2対応ブラウザーが必要。READMEの手順は、ソースを展開して `npm ci --ignore-scripts`、`npm run check`、`npm start` の順に実行し、ブラウザーでローカルビューアーを開く。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Releasesのソースアーカイブを展開する。2. Node.js 22以上とWebGL 2対応ブラウザーを用意する。3. プロジェクト内で `npm ci --ignore-scripts`、`npm run check`、`npm start` を実行する。4. ブラウザーでローカルビューアーを開く。精緻化する場合はBlender 4.5をインストールし、起動コマンドを `npm run studio` にする。

## 変更履歴

- 2026-12-26: 初回登録
