---
name: "make-the-film"
genre: "video-gen"
url: "https://github.com/JamesDimachkie/make-the-film"
repo: "JamesDimachkie/make-the-film"
license: "Apache-2.0"
stars: 986
language: "unknown"
created: "2026-11-29"
updated: "2026-12-06"
forks: 102
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 8130
archived: false
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2134013077418844620"]
fetched_at: "2026-12-23T12:52:16.086412+00:00"
---

# make-the-film

## 出来ること

- 短編映像の制作をエージェントに指示する。独自レンダラーと合成音声の制作、同期したタイムラインの構築、書き出し後の検査を工程に含む。

## 目的・背景

- 映像の題材、画風、テンポ、音を制作者に委ね、各作品に合わせて描画処理をコードで作るための制作手順。作者は試作比較と32秒の映像例をREADMEで紹介している。

## 依存関係

- 映像の書き出しには ffmpeg と ffprobe が必要。独自レンダラーの実装例として NumPy、OpenGL/GLSL、CUDA、Skia、Cairo、Pillow が挙げられている。すべてが必須という記載はない。

## 実行条件

- 導入コマンドには Node.js が必要。Agent Skills を読み込めるエージェントを使用する。複雑な描画には NVIDIA GPU を推奨。CPU のみでも特に2D、ピクセルアート、ベクター作品に利用できると作者は説明している。OSの対応範囲はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js がある端末で `npx skills add JamesDimachkie/make-the-film` を実行する。
2. `ffmpeg` と `ffprobe` が PATH にあることを確認する。
3. エージェントにスキルを読み込ませ、希望する映像を1〜2文で伝える。
4. 必要なら低解像度の試写と同期したステレオ音声を指定し、本番描画前に確認する。

## 変更履歴

- 2026-12-23: 初回登録
