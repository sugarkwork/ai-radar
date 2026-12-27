---
name: "FrameBaker"
genre: "other"
url: "https://github.com/taotao7/FrameBaker"
repo: "taotao7/FrameBaker"
license: "MIT"
stars: 224
language: "TypeScript"
created: "2026-08-05"
updated: "2026-09-02"
forks: 30
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 20605
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2137005545404166190"]
fetched_at: "2026-12-27T16:28:44.603703+00:00"
---

# FrameBaker

## 出来ること

- GIF・MP4からのフレーム抽出、PNGの取り込み、背景除去、素材ライブラリでの確認に対応。PixiJSの編集画面ではオニオンスキン表示、フレームごとの位置・拡大縮小・回転・不透明度・クロップ・表示時間を調整でき、タイムライン編集や再生プレビュー、スプライトシート出力もできる。動画フレーム抽出では、フレームを指定するか時間範囲とFPSを設定し、1回に最大64フレームを素材として取り込める。

## 目的・背景

- ピクセルアートのコマ送りアニメーションを編集するためのBun製フルスタックアプリ。素材の取り込みからフレーム調整、タイムライン編集、プレビュー、スプライトシート出力までを扱う。

## 依存関係

- Bun 1.3以上が必須。GIF・MP4のフレーム抽出にはffmpegが必要。背景除去エンジンにはuvまたはPython 3が必要で、READMEではuvを推奨。ブラウザー側はWebGL対応のモダンブラウザーが必要。PNG取り込みと編集にはffmpegは不要。

## 実行条件

- Windows 10/11、macOS、Linuxに対応するとREADMEに記載。`bun install` の後、開発時は `bun dev`、本番起動は `bun start`。背景除去は任意で、セットアップを省略した場合はパススルー動作になる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Bun 1.3以上を用意し、必要に応じてffmpegをインストールする。2. リポジトリで `bun install` を実行する。3. `bun dev` または `bun start` で起動する。4. GIF・MP4・PNG素材を取り込み、素材ライブラリで確認してから編集画面へ配置する。背景除去を使う場合はREADME記載の `scripts/setup_matting.sh` またはWindows用PowerShellスクリプトを実行する。

## 変更履歴

- 2026-12-27: 初回登録
