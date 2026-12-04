---
name: "ozz-animation"
genre: "3d-motion"
url: "https://github.com/guillaumeblanc/ozz-animation"
repo: "guillaumeblanc/ozz-animation"
license: "unknown"
stars: 3204
language: "C++"
created: "2015-08-24"
updated: "2026-08-01"
forks: 378
open_issues: 29
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 128681
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIのライセンス値はunknownだが、READMEはMIT Licenseで配布と記載。ライセンスファイルとの照合は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/flxrnc/status/2120237588594217105"]
fetched_at: "2026-11-30T07:42:36.164118+00:00"
---

# ozz-animation

## 出来ること

- キャラクターアニメーションのランタイム再生（読み込み、サンプリング、ブレンドなど）を提供するC++ライブラリ。gltf、FBX、Collada、OBJ、3ds、dxfからランタイム向けデータへ変換するツールチェーンも含む。

## 目的・背景

- レンダラーやゲームエンジンに依存しない低レベル実装として、データ指向設計により性能とメモリ制約を重視するとREADMEは説明している。

## 依存関係

- ランタイムコード（ozz_base、ozz_animation、ozz_geometry）はC++17とC/C++標準ライブラリのみに依存するとREADMEに記載。サンプル、ツール、テストはglfw、tinygltf、FBX SDK、jsoncpp、gtestなどの外部ライブラリに依存する。

## 実行条件

- WebAssembly、Linux、macOS、Windowsでテスト済みとREADMEに記載。対象アーキテクチャはx86、x86-64、ARM。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEからリンクされる公式サイトにドキュメントとサンプルがある。READMEの記載だけでは具体的なビルド・実行コマンドは確認できない。

## 変更履歴

- 2026-12-04: 初回登録
