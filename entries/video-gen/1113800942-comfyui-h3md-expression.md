---
name: "H3MD Expression Studio"
genre: "video-gen"
url: "https://github.com/1113800942/ComfyUI-H3MD-Expression"
repo: "1113800942/ComfyUI-H3MD-Expression"
license: "AGPL-3.0"
stars: 7
language: "Python"
created: "2026-11-24"
updated: "2026-11-29"
forks: 3
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 6
size_kb: 10333
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/mapte_fireball/status/2125392000468017225"]
fetched_at: "2026-12-28T09:37:40.536547+00:00"
---

# H3MD Expression Studio

## 出来ること

- ComfyUI用の表情編集ノード。顔画像を読み込み、22種類の内蔵表情やスライダーで眉・目・頬・口・顔の向きを調整できる。短い動画（最大6秒）から表情をコピーし、タイムライン上のフレームをPNG画像として出力できる。H3向けRefModの作成にも対応。

## 目的・背景

- 表情をスライダー、内蔵ライブラリ、または動画から用意し、H3 RefModまたは表情を変更した静止画として使うツール。READMEでは、涙や鼻のしわ、額の線などは顔を動かす方式では描けず、動画プロンプトで説明するよう案内している。

## 依存関係

- 標準的なComfyUI環境以外にpipパッケージは不要とREADMEに記載。初回利用時にLivePortraitの顔モデル（約520 MB）をmodels/liveportraitへダウンロードする。画像出力や編集機能には追加要件なし。H3 RefMod作成にはMiniMax H3 video VAEとComfyUI-MiniMaxH3Modのノードが必要。中国語で表情説明を書いて英語プロンプトに変換する場合は、models/text_encodersにQwen3-VLテキストエンコーダーが必要。

## 実行条件

- ComfyUIのcustom_nodesへGit cloneするか、ComfyUI Managerで「H3MD Expression」を検索して導入し、ComfyUIを再起動する。初回利用時にLivePortrait顔モデルを取得する。動画からの表情コピーは、安定した近距離・正面向きの顔で最も良好に動作するとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI/custom_nodesで `git clone https://github.com/1113800942/ComfyUI-H3MD-Expression` を実行してComfyUIを再起動する。ワークフロー例は `example_workflows/H3MD_Expression.json`。ノード「H3MD Expression Studio」を使い、画像を読み込んで表情を編集または動画からコピーし、画像出力またはRefMod作成を行う。

## 変更履歴

- 2026-12-28: 初回登録
