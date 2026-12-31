---
name: "Magic Girl"
genre: "other"
url: "https://github.com/drgoldenpants/Magic-Girl"
repo: "drgoldenpants/Magic-Girl"
license: "unknown"
stars: 24
language: "HTML"
created: "2026-12-26"
updated: "2026-12-31"
forks: 4
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5008498
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載に基づく登録で、実機での動作や成果物の再現性は独立確認していない。README抜粋が末尾で途切れているため、未提示部分は評価していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/studio_yebisu/status/2138566692330758578"]
fetched_at: "2026-12-31T17:00:07.124838+00:00"
---

# Magic Girl

## 出来ること

- READMEでは、コードから全フレームを描画する映像作品と、3D・painted-1・painted-2の3つの見た目を説明している。`index.html`はWebGL2対応ブラウザーで再生でき、`node tools/build.mjs`でソースとアセットを結合してページを作る。動画レンダリングには`tools/render_film.mjs`を使い、分割レンダリングと結合の手順も記載されている。

## 目的・背景

- 短い映像クリップのショットをコードで再構成した作品。READMEによると、参照映像からカメラ経路やポーズ、地形・雲などの粗い配置情報を数値として読み取り、映像素材のフレーム・テクスチャ・切り抜きはリポジトリに保存していない。ピクセル単位の複製ではなく、カメラや衣装などに意図的な差を付けていると説明されている。

## 依存関係

- README記載のページ生成はNode.jsを使用する。動画レンダリングにはNode、PlaywrightとChromium、ffmpegが必要。単体ページの再生にはWebGL2対応ブラウザーが必要とされている。

## 実行条件

- `index.html`はWebGL2対応ブラウザーで動作し、サーバー・ダウンロード・ライブラリは不要とREADMEに記載。スマートフォンではライブ映像に必要なメモリーが足りないため、`film.mp4`を再生する構成と説明されている。動画レンダリング時の解像度・フレームレート・尺は完成映像について1920×1080、毎秒30フレーム、約92秒と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ページを生成するにはリポジトリのルートで`node tools/build.mjs`を実行する。動画をレンダリングする例は`node tools/render_film.mjs --dir <work folder> --audio <film.wav> --master <large file.mp4> --mp4 <normal file.mp4> --limit 95`。READMEには分割レンダリングとして`node tools/render_part.mjs <work folder> D:409-600 D:600-784`、結合として`tools/join_parts.sh <folder with all pieces> <film.wav> <film.mp4>`も掲載されている。

## 変更履歴

- 2026-12-31: 初回登録
