---
name: "Reevee"
genre: "3d-motion"
url: "https://github.com/Lacuno/reevee"
repo: "Lacuno/reevee"
license: "MIT"
stars: 7
language: "Rust"
created: "2026-12-24"
updated: "2026-12-30"
forks: 1
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 1253
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/dextune/status/2138077618754949608"]
fetched_at: "2026-12-30T17:42:27.541048+00:00"
---

# Reevee

## 出来ること

- Blenderのアニメーションシーンをレンダリングし、フレームごとに画像を書き出す。READMEによると、30種類のBlenderマテリアルノード、反射、透過、法線マップ、画像テクスチャ、カメラのモーションブラー、被写界深度に対応。JPEGまたはEXRで出力できる。動く物体自体にはモーションブラーがなく、ボリューム、髪、サブサーフェス散乱、コースティクス、ディスプレイスメントには対応しない。

## 目的・背景

- Blenderから書き出したアニメーションシーンを、Appleシリコン搭載Mac上でレンダリングするRust・Metal製レンダラー。README掲載の速度比較は作者による特定の映画制作シーン・設定・M3 Maxでの測定で、他のシーンや環境での速度を保証するものではない。

## 依存関係

- Blender連携には配布されているBlenderアドオンを使用する。README記載の自前ビルドではAppleシリコン搭載MacとmacOS 15以降が必要。

## 実行条件

- Blenderアドオン利用にはAppleシリコン搭載Mac、macOS 15以降、Blender 5.2が必要。アドオンがBlenderからシーンを渡し、Reeveeが描画する。プログラム自体は.blendファイルを直接開かない。大きなシーンは多くのメモリを要する場合があり、READMEでは大規模シーンのメモリ見積もりにも誤差があると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リリースから `reevee-…-macos-arm64.zip` を取得し、展開せずにBlenderの Edit > Preferences > Add-ons > Install from Disk から選ぶ。Render propertiesでReeveeをレンダーエンジンに指定してF12を押す。READMEは既知の制限を事前に読むよう案内している。

## 変更履歴

- 2026-12-30: 初回登録
