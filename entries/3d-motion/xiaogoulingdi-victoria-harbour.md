---
name: "维多利亚港 · 蓝调时刻"
genre: "3d-motion"
url: "https://github.com/xiaogoulingdi/victoria-harbour"
repo: "xiaogoulingdi/victoria-harbour"
license: "unknown"
stars: 0
language: "Python"
created: "2026-12-13"
updated: "2026-12-13"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 93370
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、建物輪郭は簡略化され、一般建築の高さは推定を含む。地理モデルは測量用途ではなく、航路も構図用で実航路や流体力学を再現しない。READMEにライセンスの記載はなく、利用条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/lanxi_net/status/2131999276989608016"]
fetched_at: "2026-12-27T03:59:50.556445+00:00"
---

# 维多利亚港 · 蓝调时刻

## 出来ること

- Blenderシーンには、ビクトリア・ハーバー周辺の地形、海面、建物、船、プログラム材質、空が含まれる。8つのカメラ位置を用意し、3隻の二階建てフェリー、赤い帆船、4隻の高速艇には移動キーフレームが設定されている。タイムラインの1〜300フレームを25 fpsで再生すると12秒のアニメーションを確認できる。

## 目的・背景

- READMEでは、香港のビクトリア・ハーバーの景観を、地形・主要ランドマーク・水面・船を含む3Dシーンとして提示している。局所等距近似を使い、模型は景観展示用とされる。

## 依存関係

- 付属のBlenderシーンを開くのにMCP、スクリプトの読み込み、ネット接続は不要。README記載の任意の再構築手順にはBlender実行ファイル、`scripts`と`data`のディレクトリが必要。

## 実行条件

- READMEではBlender 5.3.0で制作したと説明。視点確認は3Dビューで`Z`を押してRenderedを選択し、現在のカメラからのレンダリングは`F12`。GPUレンダリングについてはApple M6上のMetal記録が説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `victoria_harbour.blend`をBlenderで開き、3Dビューで`Z`→Renderedを選択して視点を回転する。現在のカメラから出力するには`F12`を押す。スクリプトで別コピーを再構築する場合は、プロジェクトルートでREADME記載のBlenderコマンドを実行する。

## 変更履歴

- 2026-12-27: 初回登録
