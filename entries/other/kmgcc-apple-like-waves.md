---
name: "apple-like-waves (alwave)"
genre: "other"
url: "https://github.com/kmgcc/apple-like-waves"
repo: "kmgcc/apple-like-waves"
license: "MIT"
stars: 77
language: "Swift"
created: "2026-11-24"
updated: "2026-12-14"
forks: 5
open_issues: 0
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 18
size_kb: 10384
archived: false
flags: ["low-quality"]
risk_notes: "READMEのWebコード例では analyzer を作成している一方、render() 内で未定義の analyzerNode を参照しています。掲載手順を使う際は音声入力ノードの接続と変数名を確認してください。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135273381742473474"]
fetched_at: "2026-12-22T23:19:53.409068+00:00"
---

# apple-like-waves (alwave)

## 出来ること

- 公式READMEでは、PCM音声を解析して、音量やリズムに反応するカプセル状のスペクトラム表示を描画するコンポーネントと説明されています。SwiftUI、AppKit、HTML Canvas向けの表示方法が記載され、帯域数、色、幅、間隔、感度などを調整できます。

## 目的・背景

- READMEはAppleのシステム音声スペクトラムのアニメーションを参考にしたと説明しています。音楽プレイヤー、録音ツール、インタラクティブな音声UIでの利用例を挙げています。

## 依存関係

- Webではnpmで `@apple-like-waves/core` と `@apple-like-waves/canvas` を導入する手順がREADMEにあります。SwiftではSwift Package ManagerにGitHubパッケージを追加し、Targetに `Alwave` を指定する手順が記載されています。

## 実行条件

- README記載のSwift対応環境はiOS 16以降、macOS 14以降です。Web版はHTML Canvasを使う例が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Web: `npm install @apple-like-waves/core @apple-like-waves/canvas` を実行し、`createSpectrumAnalyzer` と `AlwaveCanvasRenderer` を読み込みます。解析器にPCMサンプルを渡して `step(dt)` で値を取得し、Canvasレンダラーで描画する例がREADMEにあります。READMEの例には未定義の `analyzerNode` 参照があるため、音声入力ノードの設定と変数名を確認してください。Swift: Package.swiftに `https://github.com/kmgcc/apple-like-waves.git` を追加し、Targetで `Alwave` を指定します。解析器へPCMサンプルを渡し、`step(dt:)` の結果を `CapsuleSpectrumView` または `CapsuleSpectrumHostView` に渡す例が記載されています。

## 変更履歴

- 2026-12-22: 初回登録
