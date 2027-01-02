---
name: "Motion 3D por referência"
genre: "3d-motion"
url: "https://github.com/Felpborges/motion-3d-por-referencia"
repo: "Felpborges/motion-3d-por-referencia"
license: "unknown"
stars: 47
language: "JavaScript"
created: "2026-11-18"
updated: "2026-11-18"
forks: 2
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 20766
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明ではMacで制作・テスト済み。Windows向け手順は用意されているが、Windows実機では未テスト。リポジトリのライセンスは確認できず不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/AKhomssi/status/2138847684165620025"]
fetched_at: "2027-01-02T02:21:06.616644+00:00"
---

# Motion 3D por referência

## 出来ること

- Claude Codeのスキルとして、動画・画像を参照した3Dモーション、Atlasのスタイルを使ったモーション、またはゼロからの制作を支援する。READMEは、参照のカメラ・光・色・比率・焦点・リズムを測り、シーンを構築し、Chromeでフレーム単位にレンダリングしてffmpegで結合し、参照とのリズムと色を比較する手順を説明している。結果はリアルタイム向けのスタイライズされたシーンで、フォトリアル動画ではない。

## 目的・背景

- three.jsのコードを使って、参照やスタイルをもとに3Dモーショングラフィックスを作るClaude Code用スキル。Atlasには18種類のモーションについて、プレビュー、制作方法、コードが含まれる。

## 依存関係

- Node、Python 3（numpy、pillow、scipy）、ffmpeg、Chromium系ブラウザー（Google Chrome。WindowsではEdgeも利用可）が必要。リンクから参照を取得する場合はyt-dlpも必要。

## 実行条件

- Claude Codeにインストールして、新しい会話で利用する。READMEはMacとWindows向けの導入手順を掲載している。Macでは制作・テスト済み。Windows向け手順は用意されているが、Windows実機では未テスト。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順でリポジトリをインストールし、Claude Codeで新しい会話を開く。`/motion-3d-por-referencia`を実行し、動画・リンク・画像と作りたい内容を添えるか、作りたいものを文章で指定する。Atlasを使う場合は`/referencia`でスタイルを選び、テーマを入力して「Usar este estilo」の内容をClaudeに貼り付ける。

## 変更履歴

- 2027-01-02: 初回登録
