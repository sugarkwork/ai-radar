---
name: "Proper Pixel Art"
genre: "other"
url: "https://github.com/KennethJAllen/proper-pixel-art"
repo: "KennethJAllen/proper-pixel-art"
license: "MIT"
stars: 681
language: "Python"
created: "2024-09-27"
updated: "2026-12-21"
forks: 51
open_issues: 5
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 8
size_kb: 7802
archived: false
flags: ["unverified"]
risk_notes: "動画・GIF対応はREADMEに記載されていますが、フレーム間の一貫性やちらつき抑制はREADMEで確認できません。これらの効果は未確認です。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125144892774949234"]
fetched_at: "2026-12-28T00:25:23.687799+00:00"
---

# Proper Pixel Art

## 出来ること

- READMEによると、グリッドが不均一だったりアーティファクトが混じったりした高解像度のピクセルアート風画像を、ピクセル単位の解像度へ変換する。画像のほか、動画とGIFにも対応すると記載されている。利用方法はブラウザー上のHugging Face Spaces、CLI、Python API。

## 目的・背景

- READMEでは、生成モデル由来や低品質なWeb掲載画像のピクセルアートはグリッドが不均一で、通常の縮小ではうまく処理できない場合があるとしている。このツールはその変換を自動化する目的で説明されている。READMEは、画像がグリッドにおおむね揃っている場合にアルゴリズムが有効だとも述べている。

## 依存関係

- READMEに依存パッケージの一覧やバージョン指定は掲載されていない。PyPIからのインストールにはpipまたはuvを使う手順が示されている。

## 実行条件

- READMEには、ブラウザーからHugging Face Spacesを試す方法、ローカルWeb UIを起動する方法、CLI、Python APIが案内されている。CLIとPython APIは`pip install proper-pixel-art`または`uv add proper-pixel-art`で導入し、ローカルWeb UIには`proper-pixel-art[web]`の追加指定が必要。READMEの抜粋ではPythonの必要バージョンや対応OSは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIを使う場合は、READMEの例に従い`pip install proper-pixel-art`で導入し、`ppa <input_path> -o <output_path> -c <palette_size> -s <scale>`の形式で実行する。入力にはピクセルアート風の画像、動画、GIFを指定できる。パレット方式を使う場合は`-c`で色数を指定する。ブラウザーで試す場合はREADME記載のHugging Face Spacesを開く。

## 変更履歴

- 2026-12-28: 初回登録
