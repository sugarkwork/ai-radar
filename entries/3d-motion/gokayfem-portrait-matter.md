---
name: "Portrait Matter"
genre: "3d-motion"
url: "https://github.com/gokayfem/portrait-matter"
repo: "gokayfem/portrait-matter"
license: "unknown"
stars: 16
language: "GLSL"
created: "2026-12-14"
updated: "2026-12-14"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 40155
archived: false
flags: ["unverified"]
risk_notes: "素材反応・物理挙動はREADMEでインタラクティブな近似と説明されており、物理定数は操作向けに調整されています。READMEにはライセンスの記載が確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132709739780083826"]
fetched_at: "2026-12-26T10:43:10.148286+00:00"
---

# Portrait Matter

## 出来ること

- 肖像を20種類の素材（弾性復帰、永久変形、破断）で表示し、ドラッグで彫刻や照明を操作できます。矢印キーで素材切替、Spaceで中央に衝撃、Rでリセット。破断素材は長押しまたはタップで割れます。現在フレームの保存にも対応します。

## 目的・背景

- READMEでは、2014年6月17日のOur Ocean会議で撮影された米国務省写真を基にした独立したスタディと説明されています。素材ごとの光や変形、破断の反応を同一の肖像で比較する構成です。

## 依存関係

- 静的サイトの実行時に外部サービスやランタイムライブラリは不要です。形状再生成の任意手順にはApple GPUのレイトレーシングとオフラインキット記載のツールチェーン（SPIRV-Crossを含む）が必要です。

## 実行条件

- チェックアウトを `python3 -m http.server 8000` で配信してブラウザで開きます。WebGL 2とDecompressionStreamが必要です。形状再生成手順はPython 3.12の仮想環境を使います。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをチェックアウトし、ルートで `python3 -m http.server 8000` を実行してローカルサイトを開きます。矢印キーで素材を切り替え、彫刻をドラッグして変形を加えます。背景をドラッグすると照明を動かせます。

## 変更履歴

- 2026-12-26: 初回登録
