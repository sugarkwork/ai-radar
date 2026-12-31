---
name: "Sakuga-Repair"
genre: "other"
url: "https://github.com/cheapbutsimilar/Sakuga-Repair"
repo: "cheapbutsimilar/Sakuga-Repair"
license: "MIT"
stars: 0
language: "Python"
created: "2026-12-20"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 8970
archived: false
flags: ["unverified"]
risk_notes: "READMEの作例では42フレーム中34フレームが元の背景とバイト単位で一致したと説明されていますが、これは管理された作例についての記述で、独立実測ではありません。SAM 2やアップスケーラーは任意構成です。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/VFXDESK/status/2138106932418552033"]
fetched_at: "2026-12-31T08:39:07.519690+00:00"
---

# Sakuga-Repair

## 出来ること

- アニメの作画をコマ単位で修正するローカル作業台。近くのポーズから特徴を転写し、マスクを使ったレイヤー処理や輪郭の補正を行えます。複数の描画を2×2のPNGシートにまとめて外部エディターで直し、修正結果を戻す手順も用意されています。書き出し後はタイムスタンプ、音声トラック、変更フレーム、マットを確認できます。

## 目的・背景

- タイミングや構図を維持しながら、崩れた箇所など局所的な欠陥を直す用途を想定しています。READMEは、カメラや背景の動きを保ち、必要な描画だけを修正する作業例と判断基準を説明しています。

## 依存関係

- 基本利用にはuv、FFmpeg（PATH上のffprobeを含む）、Pythonが必要です。SAM 2は任意の追加構成で、モデルファイルをローカルに用意します。アップスケールにはReal-ESRGANまたはwaifu2xの実行ファイルを利用でき、どちらもなければLanczos処理に切り替わるとREADMEにあります。

## 実行条件

- READMEの参照環境はPython 3.12です。ローカルのクリップを処理でき、作例の実行にAPIキー、推論サービス、GPU、ダウンロード済みモデルは不要と記載されています。SAM 2を使う場合は別途モデル導入が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースを展開したフォルダーで `uv sync --locked` を実行し、続けて `uv run sakuga-repair ui` でUIを起動します。自分の動画は `uv run sakuga-repair scan work shot.mov` で走査し、提案を確認してから修正対象を選びます。PNGシート経由の修正は `uv run sakuga-repair pack work 7 14 --mode character` でシートを作成し、2×2配置とタイル順を保って編集・保存した後、`draft`、`export`、`verify` を実行します。

## 変更履歴

- 2026-12-31: 初回登録
