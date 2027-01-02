---
name: "Jevthoven"
genre: "other"
url: "https://github.com/cocktailpeanut/jevthoven"
repo: "cocktailpeanut/jevthoven"
license: "MIT"
stars: 18
language: "TypeScript"
created: "2026-09-17"
updated: "2026-09-18"
forks: 5
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1314
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2138991298380009787"]
fetched_at: "2027-01-02T07:14:22.034870+00:00"
---

# Jevthoven

## 出来ること

- 自然言語のプロンプトから、拍子・テンポ・形式・レーンなどの計画、楽器選択、和声、フレーズ意図、レーンごとのグルーヴ、各小節のパターンを順に決めて楽曲を作成する。ピアノロールとアレンジ画面でノートやトラックを編集でき、ブラウザー再生、プロジェクトJSONとStandard MIDI Fileの書き出しにも対応するとREADMEに記載されている。

## 目的・背景

- 一文の音楽指示から、再生・編集・書き出しができるマルチトラック作品を作るための、プロンプト中心のシンボリック音楽スタジオ。READMEによると、オフライン作曲機能、音声モデル、内蔵楽曲ライブラリはなく、各ノートはJevの保存済み判断、または明示されたfixture・手動編集に由来する。

## 依存関係

- ライブモードにはTypeSafe Jev APIのキー（`TYPESAFE_API_KEY`）が必要で、利用時にクレジットを消費するとREADMEに記載。fixtureモードはAPIキー不要。

## 実行条件

- Node.js 22.16以上。手動起動は`app`ディレクトリで依存関係をインストールし、ビルド後に起動する手順がREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pinokio経由の1クリックインストール、または手動で`app`へ移動し、`.env.example`を`.env`へコピーしてライブ用APIキーを設定（fixtureモードなら空欄可）、`npm install`、`npm run build`、`npm start`の順に実行する。

## 変更履歴

- 2027-01-02: 初回登録
