---
name: "Live2D風 キャラクタービューア"
genre: "3d-motion"
url: "https://github.com/kumi0708/Live2D-like"
repo: "kumi0708/Live2D-like"
license: "unknown"
stars: 26
language: "JavaScript"
created: "2026-12-09"
updated: "2026-12-09"
forks: 2
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 8726
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、目・口・揺れの根元などの座標は作例イラストに合わせて手動設定され、別のイラストでは調整が必要と説明されている。動作や再現性は独立確認していないため、未検証。Nano Banana 3によるパーツ分割の説明もREADME記載に基づく。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2133849765360402493"]
fetched_at: "2026-12-24T05:46:37.923193+00:00"
---

# Live2D風 キャラクタービューア

## 出来ること

- パーツに分割したイラストをブラウザ上で三角形メッシュにして動かす。READMEの説明では、マウスに合わせて顔と目が動き、まばたき・呼吸・髪や羽の揺れが自動で加わる。クリックで跳ね、ドラッグでキャラクターを引っぱり、配置編集モードでパーツの移動・拡大縮小・回転もできる。Cubism SDKは使わず、Cubismモデルファイル（.moc3など）との互換性もない。

## 目的・背景

- READMEによると、Nano Banana 3で分割した一枚絵のパーツを使い、Live2D風に動かすビューアとして作成。README記載の公開デモ：https://kumi0708.github.io/Live2D-like/

## 依存関係

- ビューアはHTML、CSS、JavaScript、WebGL 1.0で構成され、外部ライブラリとビルド工程は不要とREADMEに記載。配置推定スクリプト tools/fit_parts.py の実行にはPython 3、numpy、Pillowが必要。

## 実行条件

- 公開デモをブラウザで開くか、リポジトリのフォルダで `python3 -m http.server 8931` を実行してHTTP経由で開く。READMEでは、`file://` で index.html を直接開くと画像の読み込みができず動作しないと説明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の公開デモを開く：https://kumi0708.github.io/Live2D-like/ 。ローカルで使う場合はリポジトリのフォルダで `python3 -m http.server 8931` を実行し、ブラウザからそのHTTPサーバーへアクセスする。配置推定も行う場合は `python3 tools/fit_parts.py` を実行する（Python 3、numpy、Pillowが必要）。

## 変更履歴

- 2026-12-24: 初回登録
