---
name: "Open Water"
genre: "3d-motion"
url: "https://github.com/ivanfioravanti/open-water-webgpu"
repo: "ivanfioravanti/open-water-webgpu"
license: "unknown"
stars: 47
language: "JavaScript"
created: "2026-12-13"
updated: "2026-12-13"
forks: 10
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 754
archived: false
flags: ["unverified"]
risk_notes: "機能・描画方式・実行手順はREADMEの記述に基づく。実機での動作や再現性は独立確認していない。READMEではリポジトリのライセンスは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132747487609782307"]
fetched_at: "2026-12-26T10:28:17.442719+00:00"
---

# Open Water

## 出来ること

- READMEによると、WebGPUで海や海洋生物をリアルタイム描画する101秒のインタラクティブ映像。単体HTMLをWebGPU対応ブラウザーで開いてオフライン再生でき、操作キーで場面移動・視点変更・音声切り替えなどを行えると説明されている。

## 目的・背景

- ザトウクジラが外洋からサンゴ礁を経て子どものもとへ向かう映像体験を、ブラウザー内で再生するプロジェクト。READMEには、海面・水中の描画、動物や船の形状、終盤の水滴表現などの実装概要が記載されている。

## 依存関係

- READMEではパッケージ不要とされている。音声はWeb Audio APIでローカル生成し、音声ファイルやリモート素材を必要としないとの説明。

## 実行条件

- 単体HTMLをダウンロードして、WebGPUとハードウェアアクセラレーションを有効にしたブラウザーで開く方法がREADMEに記載されている。ソースからはindex.htmlを開いて実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Watch offline」にあるstandalone HTMLファイルを開き、GitHub上で「Download raw file」を選択。ダウンロードしたHTMLをWebGPU対応ブラウザーで開く。ソースを使う場合はindex.htmlを開く。バンドル再生成は `node bundle.mjs`、README記載の検査は `node check.mjs`。

## 変更履歴

- 2026-12-26: 初回登録
