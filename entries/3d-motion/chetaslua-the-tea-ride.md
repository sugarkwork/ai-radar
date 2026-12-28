---
name: "The Tea Ride"
genre: "3d-motion"
url: "https://github.com/ChetasLua/the-tea-ride"
repo: "ChetasLua/the-tea-ride"
license: "unknown"
stars: 177
language: "HTML"
created: "2026-11-24"
updated: "2026-11-24"
forks: 33
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 6423
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載されたApple silicon環境での60 fps・3.7 megapixelsという性能値は作者の報告で、独立実測ではない。リポジトリのライセンスはAPI上unknownで、READMEが明示するMITライセンスはthree.jsに対するもの。作品コード自体の利用条件は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2125255123266044045"]
fetched_at: "2026-12-28T03:54:52.347962+00:00"
---

# The Tea Ride

## 出来ること

- three.js r180をページ内に含む単一HTMLで、ブラウザ上で操作できる81.6秒の3D映像を再生する。コードからメッシュ、テクスチャ、シェーダー、動き、音を生成する。入力操作で視点移動、ズーム、音楽演奏、再生制御などができる。READMEには音符に合わせて画面内の要素が動く仕組みも説明されている。

## 目的・背景

- 巨大なペリカンに乗って茶を飲む若者を描く短編映像作品。市場、茶休憩、レモン追跡、夕景の桟橋、夜のランタン飛行を経て、木版画風の画面に戻る構成とされる。

## 依存関係

- READMEによると、ページ内のライブラリはインライン化されたthree.js r180のみで、アドオン、物理エンジン、音声ライブラリは使わず、画像・モデル・フォント・音声ファイルも同梱しない。制作ツール群はNode、Python 3、Pillow、NumPy、ローカルChromeを必要とし、最終動画出力にはffmpegも必要とされる。

## 実行条件

- READMEではindex.htmlをダウンロードし、WebGL 2対応のデスクトップブラウザで開いて、音を開始するため一度クリックする手順が示されている。ネットワーク接続なしでディスクから実行できるとの説明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 配布済みのindex.htmlをWebGL 2対応デスクトップブラウザで開き、画面を一度クリックする。ソースからビルドする場合はリポジトリ内で `python3 tools/build.py` を実行する。

## 変更履歴

- 2026-12-28: 初回登録
