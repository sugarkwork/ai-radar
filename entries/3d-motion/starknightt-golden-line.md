---
name: "The Golden Line"
genre: "3d-motion"
url: "https://github.com/StarKnightt/golden-line"
repo: "StarKnightt/golden-line"
license: "MIT"
language: "HTML"
archived: false
flags: ["unverified"]
risk_notes: "WebGPUが必要。READMEでは現行のデスクトップ版ChromeまたはEdgeとGPUを実行条件に挙げています。RTX 4060での測定やロード時間は作者の記述で、独立した動作確認ではありません。"
stars: 460
forks: 91
open_issues: 0
size_kb: 7608
created: "2026-11-29"
updated: "2026-12-22"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130746806195585320"]
fetched_at: "2026-12-28T09:35:08.675640+00:00"
---

# The Golden Line

## 出来ること

- ブラウザーで蒸気機関車に乗る風景を表示します。運転室、車窓、線路脇など5種類のカメラ視点に加え、視点を自動で切り替えるDirectorモードがあります。時刻変化、草木や蒸気の描画、反射や影などを含みます。

## 目的・背景

- READMEによると、列車・風景・水・空・蒸気・音・UIはコードで生成され、画像、3Dモデル、録音素材は使われていません。冒頭の区間は手作業で配置し、その先はseedに基づいて地形や駅などの区間を並べる構成です。

## 依存関係

- READMEではThree.jsを使用し、ローカルで変更・ビルドする場合はpnpm installを案内しています。three.jsは単一HTMLファイルにバンドルされています。

## 実行条件

- READMEではWebGPU対応の現行デスクトップ版ChromeまたはEdgeとGPUを案内しています。ローカルではindex.htmlを開いて実行できます。タッチ画面では視点操作とボタン操作ができますが、カメラや速度の変更にはキーボードが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: リポジトリをcloneし、`pnpm install`、`pnpm dev`で開発サーバーを起動します。配布版を再ビルドする場合は`pnpm build`を実行します。実行だけならChromeまたはEdgeで`index.html`を開きます。

## 変更履歴

- 2026-12-28: 初回登録
