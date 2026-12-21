---
name: "woora"
genre: "other"
url: "https://github.com/zaffre001/woora"
repo: "zaffre001/woora"
license: "MIT"
stars: 7
language: "C#"
created: "2026-12-17"
updated: "2026-12-21"
forks: 2
open_issues: 1
commits_30d: 59
commit_cadence: "daily"
commits_90d: 59
size_kb: 153116
archived: false
flags: []
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
risk_notes: ""
sources: ["https://x.com/aiaicreate/status/2134573011680604332"]
fetched_at: "2026-12-21T03:58:55.823576+00:00"
---

# woora

## 出来ること

- 公式READMEによると、レイヤー分けされたPSDまたはPNGフォルダーから2Dキャラクターをリグ・アニメーションし、Unity、Godot、ブラウザーで再生できる。髪や布の物理、顔の表情・向き、IK、衣装、クリップの重ね再生などを説明している。これらはREADMEに記載された機能で、個別に動作を確認した結果ではない。

## 目的・背景

- READMEは、ビジュアルエディターでタイムラインやウェイトを直接編集する代わりに、AIエージェントがテキストファイルとコマンドでリグを編集するツールとして紹介している。利用者がキャラクター上に描画・指示を残し、エージェントがノートを読み取ってリグを変更する手順も掲載されている。

## 依存関係

- READMEのクイックスタートでは、動かすパーツごとに分けたレイヤー画像と.NET SDK 8以降を要求している。READMEは.NET SDKなしで実行する方法もRequirements節にあるとしているが、その詳細は今回提供されたREADME本文に含まれていない。

## 実行条件

- READMEの記載では、Claude Codeではマーケットプレイスプラグインを導入し、Codexなど他のエージェントではリポジトリをcloneしてAGENTS.mdを参照させる。コマンドを直接使う例として `./woora review examples/bear/rig.json -o review.png` と `./woora view danmu/rig.json --set head.turn=12 --show bones -o view.png` がある。WindowsのcmdとPowerShellでは `./woora` の代わりに `.\woora.cmd` を使い、PowerShellではカンマを含む値を引用符で囲むようREADMEが案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`git clone https://github.com/zaffre001/woora && cd woora` で取得後、`./woora review examples/bear/rig.json -o review.png` を実行してレビュー画像を出力する。自分の素材を使う場合は、レイヤー分けした画像と.NET SDK 8以降を用意し、PSDを `./woora import hero.psd -o hero` で読み込む。その後エージェントに `rig.json` を編集させ、`./woora review` などで確認する手順がREADMEに記載されている。

## 変更履歴

- 2026-12-21: 初回登録
