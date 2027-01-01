---
name: "viral-hook-launch"
genre: "video-gen"
url: "https://github.com/atharvamhaske/viral-hook-launch"
repo: "atharvamhaske/viral-hook-launch"
license: "MIT"
stars: 452
language: "TypeScript"
created: "2026-12-23"
updated: "2026-12-30"
forks: 31
open_issues: 1
commits_30d: 22
commit_cadence: "daily"
commits_90d: 22
size_kb: 32017
archived: false
flags: ["unverified"]
risk_notes: "最初の1秒は明暗が速く切り替わり、点滅に敏感な人に害を及ぼす可能性があるとREADMEに記載。Remotionは大企業で利用する場合ライセンスが必要。サイトによってはブランド情報の推定を誤ることがある。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138754570717155780"]
fetched_at: "2027-01-01T02:24:28.329638+00:00"
---

# viral-hook-launch

## 出来ること

- WebサイトのURLを入力し、ブランド要素とサイト画面を読み取って、7秒のローンチ動画を生成するエージェントスキル。READMEによると出力は1920×1080、60 fpsのMP4。サイトからロゴ、ブランドカラー、フォント、見出し、スクリーンショットを取得し、検出内容は`src/brand.json`で修正できる。

## 目的・背景

- サイトごとのブランド要素を使った短いローンチ動画を作成する。READMEは、ロゴを中央に置き、30シーンを切り替える構成を説明している。

## 依存関係

- エージェント経由で使う場合は`npx skills add atharvamhaske/viral-hook-launch`で導入する。エージェントなしで使う場合はNode.js 22.18以降が必要。ffmpegはチェックシート作成にのみ使用するとREADMEに記載。

## 実行条件

- エージェント利用時は「make a viral hook launch video for https://your-site.com」のように依頼する。エージェントなしでは`skills/viral-hook-launch/film`をコピーし、`npm install`、`npm run brand -- https://your-site.com`、必要に応じて`src/brand.json`を編集し、`npm run render`と`npm run sheet`を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add atharvamhaske/viral-hook-launch`でスキルを導入する。
2. エージェントに対象サイトのURLを指定して動画生成を依頼する。
3. 生成された`out/hook.mp4`を確認する。

エージェントを使わない場合は、README記載のNode.js要件を満たした環境でfilmディレクトリをコピーし、brand、render、sheetの各コマンドを実行する。

## 変更履歴

- 2027-01-01: 初回登録
