---
name: "Prehistoric Animal Museum"
genre: "link-service"
url: "https://github.com/s010s/prehistoric-animal-museum"
repo: "s010s/prehistoric-animal-museum"
license: "AGPL-3.0"
stars: 1284
language: "TypeScript"
created: "2026-08-04"
updated: "2026-12-01"
forks: 155
open_issues: 4
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 80
size_kb: 1072195
archived: false
flags: ["unverified"]
risk_notes: "投稿は18種と説明していますが、READMEは全60展示と記載しています。投稿の種数は確認できません。README上のライセンスはコードがAGPL-3.0-only、オリジナル文章・ナレーション・展示背景等がCC BY-NC-SA 4.0で、第三者素材には個別条件があります。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/bkdgiffug/status/2121795572835176553"]
fetched_at: "2026-12-17T03:13:17.678643+00:00"
---

# Prehistoric Animal Museum

## 出来ること

- 公式READMEによると、先史時代の動物展示を英語または簡体字中国語で閲覧でき、モデルをドラッグして回転、ピンチまたはスクロールで拡大縮小できます。短いナレーションは英語・中国語で、手動再生です。保護者向けガイドには生息年代、化石の発見地域、大きさ、食性、分類、出典が含まれます。画面サイズに応じた表示、キーボード操作、動きを減らす設定への対応も記載されています。READMEは60展示とし、化石に残らない色や軟組織など一部を証拠に基づく芸術的復元と説明しています。

## 目的・背景

- 作者は、娘がテレビの恐竜番組を怖がった経験から、追跡や戦いを中心とせず、子どもが動物を選んで観察し、保護者と一緒に話せる場所を作ったとREADMEで説明しています。主に2～6歳の子どもと保護者を想定しています。

## 依存関係

- READMEに記載されたローカル開発要件はNode.js 22.13以降です。実行時にAIサービスへの呼び出しはなく、モデル、画像、ナレーションは用意済みの静的素材と説明されています。依存パッケージの詳細はREADME本文では確認できません。

## 実行条件

- 初回は端末の言語設定に従い、その後も英語と簡体字中国語を切り替えられます。アカウント不要で、READMEは広告なしと説明しています。ローカル開発にはNode.js 22.13以降が必要です。

対応言語: UIと言語切替は英語・簡体字中国語。ナレーションも英語・中国語。（出典: https://github.com/s010s/prehistoric-animal-museum）
日本語対応: READMEに記載のUIと言語切替、ナレーションの対応は英語・簡体字中国語。日本語対応はREADMEから確認できない。（出典: https://github.com/s010s/prehistoric-animal-museum）

## 最短手順

- リポジトリを取得してNode.js 22.13以降を用意し、`npm ci`、続けて`npm run dev`を実行します。全60展示をローカルでビルドして配信する場合は、`npm run build`の後に`node server.mjs dist --host 127.0.0.1 --port 4277`を実行します。

## 変更履歴

- 2026-12-17: 初回登録
