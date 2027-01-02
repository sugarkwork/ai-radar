---
name: "Shadow Dance / 影舞"
genre: "3d-motion"
url: "https://github.com/niladminnil/shadow-dance"
repo: "niladminnil/shadow-dance"
license: "GPL-3.0"
stars: 8
language: "JavaScript"
created: "2026-11-28"
updated: "2026-12-20"
forks: 2
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 10
size_kb: 13199
archived: false
flags: ["unverified"]
risk_notes: "READMEではWindowsポータブル版は未署名と記載。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2139353516774658481"]
fetched_at: "2027-01-02T14:43:40.327029+00:00"
---

# Shadow Dance / 影舞

## 出来ること

- 分層PSDから骨格とメッシュの下書きを生成し、リグ、ウェイト、表情、アニメーションを編集できる2D骨格アニメーションエディター。v0.8.5では二軸変形器、4×4格子、動作リターゲット、接地防滑、粒子ルールとインタラクション状態図を案内。Godot・Unity向け出力、インタラクティブHTML、動画・画像系列などの出力形式をREADMEに記載。

## 目的・背景

- 同じ2Dキャラクター工程から、ゲームキャラクター、インタラクティブなWebページ、短編映像などを制作・出力するための編集ツール。READMEには、PSD切片への描画、骨格アニメーション、粒子・音響、複数形式へのエクスポートを説明。

## 依存関係

- ソース実行はNode.js 22以降。Windowsポータブル版のデスクトップ画面にはMicrosoft Edge WebView2 Runtimeが必要で、無頭レンダリングはMicrosoft Edgeを使用。動画姿勢・音素アラインメントには任意の追加依存関係が必要とREADMEにあるが、依存の詳細は該当箇所に記載なし。

## 実行条件

- READMEはWindows 10/11 x64向けポータブル版を案内し、WebView2 Runtimeを必要条件としている。ソース実行はNode.js 22以降とWebGL2対応ブラウザー。README記載の検証範囲は回帰124組、ランダム編集102,400ステップ、Spine 4.2/4.3ランタイム読み込み、Godot 4.5.1での180烘焙フレーム確認。Unityは独立C#テスト済みで、エディターインポートとシェーダーは未実測と明記。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語はUI言語として記載されている。アニメーション等の言語依存機能についての対応範囲はREADMEから確認できない。（出典: https://github.com/niladminnil/shadow-dance）

## 最短手順

- README記載のWindows手順: v0.8.5のWindows x64 ZIPを取得して完全に展開し、Windows-x64フォルダー内のShadow Dance.exeを起動する。同じフォルダーのWebView2 DLL 3個を保持する。素材をウィンドウへドラッグするか、ファイルメニューからテンプレートを開く。

## 変更履歴

- 2027-01-02: 初回登録
