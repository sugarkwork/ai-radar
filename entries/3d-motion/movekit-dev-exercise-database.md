---
name: "MoveKit Exercise Database"
genre: "3d-motion"
url: "https://github.com/movekit-dev/exercise-database"
license: "CC-BY-4.0"
flags: ["unverified"]
risk_notes: "元投稿にあるトイレの3Dシミュレーションや空気圧シリンダーの設計は、添付READMEでは確認できない。データセットの内容・利用条件はREADMEの記述に基づき、実用性や再現性は未確認。"
repo: "movekit-dev/exercise-database"
stars: 337
forks: 35
open_issues: 3
size_kb: 1559
language: "HTML"
created: "2026-12-02"
updated: "2026-12-20"
archived: false
commits_30d: 18
commits_90d: 18
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/thegreatest_sv/status/2134974384724976086"]
fetched_at: "2026-12-21T20:28:30.788802+00:00"
---

# MoveKit Exercise Database

## 出来ること

- READMEによると、697件の運動データをJSON・CSVで公開。運動名、別名、筋肉、器具、動作パターン、MET推定値などを含み、12言語の翻訳データと、旧ExerciseDBおよびfree-exercise-dbとのID対応表も提供する。3D動画・ポスターは開発・ステージング・評価用の透かし入りプレビューとして案内されている。

## 目的・背景

- READMEでは、ExerciseDBの代替となるオープンな運動データセットとして説明されている。作者は、商用の3Dアニメーションライブラリを背景に挙げている。

## 依存関係

- README記載のJSON・CSVデータ取得にAPIキーは不要。jsDelivr CDNから配信される。

## 実行条件

- READMEには、Next.js、React Native、Flutter、SwiftUI、Python向けのセットアップ例があると記載。メタデータはCC BY 4.0。透かし入りの動画・ポスターは開発、ステージング、評価用途に限定され、商用利用向けの非透かし素材は有料パックとして説明されている。

対応言語: READMEに記載された運動データの言語は英語、ブラジルポルトガル語、スペイン語、ドイツ語、フランス語、イタリア語、トルコ語、ポーランド語、韓国語、日本語、ヒンディー語、アラビア語、中国語（簡体字）。（出典: https://github.com/movekit-dev/exercise-database）
日本語対応: READMEの言語一覧に `ja` が含まれ、日本語の翻訳データを提供すると説明されている。（出典: https://github.com/movekit-dev/exercise-database）

## 最短手順

- README記載のCDN URLから `data/exercises.json` または `data/exercises.csv` を取得する。翻訳データは `data/i18n/{locale}.json` から取得できる。必要に応じて本番利用では、READMEが案内するリリースタグを指定してメタデータの版を固定する。

## 変更履歴

- 2026-12-22: 初回登録
