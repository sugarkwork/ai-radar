---
name: "banana3-25d-parallax"
genre: "3d-motion"
url: "https://github.com/maobao-ai/banana3-25d-parallax"
repo: "maobao-ai/banana3-25d-parallax"
license: "MIT"
stars: 1401
language: "Python"
created: "2026-12-09"
updated: "2026-12-15"
forks: 142
open_issues: 0
commits_30d: 20
commit_cadence: "daily"
commits_90d: 20
size_kb: 2275
archived: false
flags: ["unverified"]
risk_notes: "README記載の画質・速度の実測値は作者による報告であり、独立検証は未確認。Nano Banana 3の利用可否や制限はAntigravity側の条件に依存し、詳細はREADMEに記載されていない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133899579523481820"]
fetched_at: "2026-12-24T06:30:23.539816+00:00"
---

# banana3-25d-parallax

## 出来ること

- 静止画を3〜6層のRGBA画像に分解し、原画像の画素を前景・主体層へ貼り戻して整列した後、複数平面を3Dピンホールカメラで投影して2.5D視差動画を生成する。READMEには6種類のカメラプリセット、60fpsレンダリング、SSIM・PSNR・MAEによる誤差レポートの機能が記載されている。

## 目的・背景

- 完成済みのイラスト、人物画、コンセプト画、ポスターなどに推し引きや横移動などのカメラ演出と粒子効果を加え、短い動画や動く壁紙を作る用途。READMEは複雑な身体演技や360度視点の回転には不向きとしている。

## 依存関係

- Python 3.10以上。README記載のPythonパッケージは pillow、numpy、opencv-python。動画のH.264/60fpsエンコードにFFmpegが必要。画像分解にはAntigravity内蔵のNano Banana 3を使用する。

## 実行条件

- READMEの手順では、Antigravityにスキルをインストールし、画像を添付してチャットで処理を依頼する。Antigravity以外ではAgent Skills対応ツールも利用可能と説明されている。FFmpegをシステムPATHに追加する必要がある。

対応言語: READMEに簡体字中国語、英語、日本語の版がある。自然言語入力で処理を依頼する具体例は中国語の指示文で示されているが、機能が受け付ける自然言語の範囲は明記されていない。（出典: https://github.com/maobao-ai/banana3-25d-parallax）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをAntigravityのスキルディレクトリへcloneし、`pip install -r requirements.txt`を実行する。Antigravityの対話画面に画像を添付し、banana3-25d-parallaxで2.5D動画にするよう依頼する。運鏡は自動選択のほか、`dolly_zoom`、`aerial_roll`、`push_in`などを指定できる。

## 変更履歴

- 2026-12-24: 初回登録
