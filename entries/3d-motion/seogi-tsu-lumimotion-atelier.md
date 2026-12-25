---
name: "LumiMotion Atelier"
genre: "3d-motion"
url: "https://github.com/SeOgi-Tsu/LumiMotion-Atelier"
repo: "SeOgi-Tsu/LumiMotion-Atelier"
license: "MIT"
stars: 12
language: "Python"
created: "2026-12-13"
updated: "2026-12-14"
forks: 0
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 56869
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・対応条件に基づく。READMEに記された作者の検証報告は独立した実測として扱っていない。README中の有料クラウド通道について、実際の料金や利用条件は各サービス側で確認が必要。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133215320404078821"]
fetched_at: "2026-12-25T19:33:28.424989+00:00"
---

# LumiMotion Atelier

## 出来ること

- READMEによると、単枚の正面立ち絵から、VTube Studioに読み込めるキャラクターモデルを制作できる。立ち絵の取り込みと位置合わせ、部品分け、隠れた領域の補完、バインド、面捕台での試演、モデルや関連ファイルの出力を同じプロジェクト内で行う。出力形式として、モデル、テクスチャ、物理、モーション、表情、VTSマッピングを挙げている。

## 目的・背景

- 自分の立ち絵を口播や軽い顔捕捉向けのキャラクターに仕立てたい人を想定したプロジェクト。READMEでは、複雑な交差、極端な横顔、全身リアルタイム捕捉、指ごとの追跡は現状の対象外としている。

## 依存関係

- READMEでは、Windows以外の手動実行方法が「実行と開発」ドキュメントに案内されている。面捕台の初回利用には約25 MiBのローカル認識エンジンを別途準備すると記載。その他の依存関係は添付READMEだけでは特定できない。

## 実行条件

- README記載の初回利用手順は、Windows 10または11のx64環境で、Releasesから `-win64.zip` のポータブル版を取得して展開し、「启动风笺.cmd」を実行する方法。ブラウザーでローカルのStudioを開く。ポータブル版はオフラインで起動可能。ソース版の初回起動では約66 MiBの実行環境をダウンロード・検証すると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Releasesから `-win64.zip` のポータブル版を取得して展開し、「启动风笺.cmd」を起動する。2. Studioで「选择立绘」から単人の正面画像を読み込むか、内蔵例を試す。3. 「本地草稿 → 生成本地草稿」でローカル草稿を作成し、必要に応じて位置合わせやクラウド通道を選ぶ。4. バインド後に「面捕台」で試演する。カメラを使う場合は面捕コンポーネントを準備してカメラを有効にする。5. 「导出模型」からVTS版を選んで出力する。

## 変更履歴

- 2026-12-25: 初回登録
