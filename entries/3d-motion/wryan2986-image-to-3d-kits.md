---
name: "image-to-3d-kits"
genre: "3d-motion"
url: "https://github.com/wryan2986/image-to-3d-kits"
repo: "wryan2986/image-to-3d-kits"
license: "unknown"
stars: 12
language: "JavaScript"
created: "2026-12-27"
updated: "2026-12-29"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 51941
archived: false
flags: ["unverified"]
risk_notes: "READMEでは初期版・開発中とされ、記載された機能や所要時間は作者の説明・作例であり独立検証されていない。Windowsは未テスト。重いモデル、GLBのみの出力、スコアが改善しても見た目が悪化する場合があるなどの制約が記載されている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2137700373880250665"]
fetched_at: "2027-01-01T08:50:12.320894+00:00"
---

# image-to-3d-kits

## 出来ること

- 参照画像をもとに、AIエージェントが不足する視点画像や寸法を用意し、Blenderで個別の3Dモデルを組み立てて参照画像と比較するキット群。READMEの作例ではシーン全体を単一のGLBとして出力し、キャラクター向けキットではスケルトンと動作を含む出力例も示されている。

## 目的・背景

- 一枚の画像からゲーム向け3D素材を作ることを目指す、初期版の作業中リポジトリ。READMEは3D生成器を使わず、エージェントがモデルを構築すると説明している。

## 依存関係

- README記載: Blender 5、ImageMagick 7（`magick`）、Python 3.9以降。画像の作成にはログイン済みCodex CLIが必要。`sculpt/`と`picturekit/draw.sh`はbash、その他のキットはzshが必要とされる。

## 実行条件

- READMEの開発・テスト環境はApple Silicon Mac、Blender 5.3。Windowsは未テストで、`sculpt/WINDOWS.md`に案内がある。キットによりシェル要件が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例（`environment/easy/`から実行）: `./kit new tower example/sheet.png`、`cp example/parts.json work/tower/`、`./kit build tower`。ほかに`creatures/`で`./kit build lowpolyfox`や`./kit moves wolf walk run`、`./kit final wolf`を実行する例が記載されている。

## 変更履歴

- 2027-01-01: 初回登録
