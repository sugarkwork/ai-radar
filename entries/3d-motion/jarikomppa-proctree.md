---
name: "ProcTree / HappyTree"
genre: "3d-motion"
url: "https://github.com/jarikomppa/proctree"
repo: "jarikomppa/proctree"
license: "unknown"
stars: 219
language: "C"
created: "2015-01-14"
updated: "2015-10-18"
forks: 40
open_issues: 4
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2875
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「数桁高速」「UVマッピング修正」はREADMEの作者による主張で、独立した性能・品質検証は確認できない。配布バイナリはWin32向けと記載され、現行環境での動作は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138492845472260532"]
fetched_at: "2026-12-31T08:53:19.412601+00:00"
---

# ProcTree / HappyTree

## 出来ること

- C++の手続き型樹木生成器とHappyTreeエディターを提供する。READMEは、生成器をCの実行時利用向けに作ったと説明している。

## 目的・背景

- 作者は、実行時にCから使える樹木生成器を求めて制作したと記載。元のproctree.jsから移植されており、READMEには移植版が元版より数桁高速でUVマッピングも修正したという作者の説明がある。独立検証の結果ではない。

## 依存関係

- 生成器自体に依存関係はない。HappyTreeエディターは、同梱のGLee、stb_image、作者改変のOpenGLフレームワーク、ImGuiに加え、SDL 1.2とglmを使用するとREADMEに記載。

## 実行条件

- HappyTreeエディターにはOpenGL 3.3が必要。READMEで案内されるバイナリはWin32版。現行OSでの動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のWin32バイナリを入手して展開し、HappyTreeを起動する。追加の幹・小枝テクスチャは任意で、使う場合は本体と同じ場所に展開する。カメラはドラッグで回転し、マウスホイールでズームする。

## 変更履歴

- 2026-12-31: 初回登録
