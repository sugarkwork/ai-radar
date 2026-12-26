---
name: "gpucanvas"
genre: "other"
url: "https://github.com/berkantay/gpucanvas"
repo: "berkantay/gpucanvas"
stars: 610
forks: 47
open_issues: 0
size_kb: 13329
language: "TypeScript"
created: "2026-11-12"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 10
commits_90d: 83
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2124148330351702478"]
fetched_at: "2026-12-26T13:43:58.228678+00:00"
---

# gpucanvas

## 出来ること

- Reactまたは通常のDOM要素をキャンバス上に配置し、WebGPUとHTML-in-Canvasが使える環境ではGPUで描画する。編集機能で要素の選択・移動・リサイズができ、スナップガイドやシェーダー効果、スナップショット、遷移も備える。エージェント向けには、表示中の要素をID付きJSONツリーとして取得し、任意領域の画像を得る機能が記載されている。これらはREADMEの説明であり、独立した動作確認ではない。

## 目的・背景

- READMEは、多数のライブReact/DOM要素を無限キャンバス上で扱い、パン・ズーム時にDOMを変換せずGPUで描画する構成を説明している。README掲載の比較ではChromeのMacBook Pro上で5,000画面を同じカメラ経路で動かしたと述べている。ベンチマーク条件や結果はREADME作者の記述として扱う。

## 依存関係

- 利用にはWebGPUとHTML-in-Canvasが必要。両方が利用できない環境では、同じAPIのCSS変換コンテナによるDOMフォールバックがあるとREADMEに記載されている。

## 実行条件

- デモはChrome 157以降のコンピューターでGPU経路を使う。古いChromeや他のChromiumでは `chrome://flags/#canvas-draw-element` を有効にして再起動する方法が記載されている。Firefox、Safari、iPhone/iPadのブラウザーではHTML-in-Canvasが未対応としてDOM版にフォールバックするとの説明。READMEはAPIをearly (0.8) とし、変更の可能性を明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のnpmパッケージ導入例は `npm install gpucanvas`。Reactでは `GpuCanvas` と `CanvasNode` を `gpucanvas/react` から読み込み、`<GpuCanvas>` 内に位置・サイズを指定した `<CanvasNode>` を配置する。エディターを使う場合は `bindEditor` を呼び、`onTransform` から `applyTransform` を呼び出す例がある。詳しいAPIやブラウザー条件はREADMEを参照。

## 変更履歴

- 2026-12-26: 初回登録
