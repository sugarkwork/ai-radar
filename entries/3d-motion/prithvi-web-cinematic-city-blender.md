---
name: "Cinematic City"
genre: "3d-motion"
url: "https://github.com/Prithvi-Web/cinematic-city-blender"
repo: "Prithvi-Web/cinematic-city-blender"
license: "MIT"
stars: 475
language: "Python"
created: "2026-12-16"
updated: "2026-12-16"
forks: 41
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 88345
archived: false
flags: ["unverified"]
risk_notes: "READMEではコマンドのテストはMacのみ。Windowsでのソース生成は未確認。生成時間や映像の品質は作者の報告。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2134887841104851084"]
fetched_at: "2026-12-21T14:47:52.084328+00:00"
---

# Cinematic City

## 出来ること

- Blenderの都市シーンをコードから組み立てる。READMEには完成シーン、映像、15章のガイド、独自のショット制作に使うClaude Codeスキルへの案内がある。

## 目的・背景

- マンハッタンを題材に、カメラ経路の推定、影からの太陽方向推定、手続き型の材質生成、レンダリング後の霞と色調整を紹介する。作者は外部モデルやテクスチャパックを使わずに制作したと述べている。

## 依存関係

- Blender 5.3以降、Python 3、ffmpeg。READMEのインストール手順ではnumpy、scipy、OpenImageIOを指定。

## 実行条件

- READMEのビルドコマンドはMacでのみテスト済み。Windowsでは完成シーンを開く方法かChapter 0の案内を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は以下。
```bash
git clone https://github.com/Prithvi-Web/cinematic-city-blender && cd cinematic-city-blender/source
python3 -m pip install numpy scipy OpenImageIO
python3 lib/textures.py
./assemble.sh cinematic_city.blend
```
生成したファイルをBlenderで開き、Numpad 0でカメラ視点に切り替える。Preferences → SystemでCycles Render Devicesを選び、F12でレンダリングする。

## 変更履歴

- 2026-12-22: 初回登録
