---
name: "Frozen Battle"
genre: "3d-motion"
url: "https://github.com/millZach/frozen-battle"
repo: "millZach/frozen-battle"
license: "unknown"
stars: 20
language: "JavaScript"
created: "2026-12-05"
updated: "2026-12-05"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 3536
archived: false
flags: ["unverified"]
risk_notes: "README記載のライブ再生速度やレンダー所要時間は作者の報告であり、独立した実測ではありません。音声素材・完成映像はMITライセンスの対象外です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131781124040864167"]
fetched_at: "2026-12-27T08:27:40.282008+00:00"
---

# Frozen Battle

## 出来ること

- Three.jsで45秒のSF映像をコードから構築・再生・レンダーする。READMEによると、艦船、惑星、リング、炎、破片、照明は読み込み時にコードで生成され、3Dモデルやテクスチャは使わない。映像は時刻の関数として構成され、任意のフレームを単独・任意順で描画できる。

## 目的・背景

- 艦隊戦の途中で時間が停止し、カメラが破壊された旗艦の内部を進み、被弾時点まで巻き戻して戦闘が再開する短編映像の制作例。

## 依存関係

- ブラウザー再生は静的Webサーバーを使用。自前レンダーにはNode.js 20以降、Google Chrome、PATH上のffmpeg、numpyを含むPython 3.10以降が必要とREADMEに記載。

## 実行条件

- ブラウザー再生はインストールやビルドなしで可能とREADMEに記載。レンダーはGPUを使うヘッドレスChromeで実行し、READMEのGPUフラグはWindows向けで、macOS/Linuxでは`--use-angle=d3d11`を外すよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ブラウザーで再生するには、リポジトリのルートで`python -m http.server 8000 -d film`を実行し、ブラウザーでローカルサーバーを開く。自前レンダーは依存条件を満たした上で`npm install`、静的サーバー起動、`node tools/render.mjs <film-url> render/frames`、`python tools/encode.py`の順に実行する。README記載のURLはここでは省略。

## 変更履歴

- 2026-12-27: 初回登録
