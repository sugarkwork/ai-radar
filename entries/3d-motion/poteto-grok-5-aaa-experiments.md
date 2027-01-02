---
name: "Grok AAA Experiments"
genre: "3d-motion"
url: "https://github.com/poteto/grok-5-aaa-experiments"
repo: "poteto/grok-5-aaa-experiments"
license: "MIT"
stars: 146
language: "JavaScript"
created: "2027-01-01"
updated: "2027-01-01"
forks: 10
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 772174
archived: false
flags: ["unverified"]
risk_notes: "初回公開のソースで、積極的な保守はされず、コード品質や保守性に時間をかけていないとREADMEに記載。シーンは高負荷で、開発・テスト環境以外のブラウザーやGPUでは遅延または起動失敗の可能性がある。事前計算データを生成したツールは含まれない。第三者コード・データはMITライセンスの対象外で、各自の条件に従う。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/tetumemo/status/2138982048044081331"]
fetched_at: "2027-01-01T23:25:55.565630+00:00"
---

# Grok AAA Experiments

## 出来ること

- WebGPUまたはWebGL 2を使い、ブラウザー上でアニメーション3Dシーン10本を再生する。ギャラリーにはライブ表示、シーン別の表示モード（ワイヤーフレーム、ライティングのみ、法線、深度など）、再生制御、フリーカメラ、シーン切り替えがある。シーンごとのURLに時刻や表示モードを指定できる。READMEでは各シーンをJavaScriptとシェーダーコード（1本はWebAssembly物理モジュール）による独自エンジンで構築し、3Dライブラリを使っていないと説明している。

## 目的・背景

- Grok 5で作成した10本のアニメーション3Dシーンと、それらをブラウザーで見るギャラリーのソースを一度限りで公開したプロジェクト。

## 依存関係

- ギャラリーを起動するためのNode.js標準機能以外の依存関係は不要とREADMEに記載。シーン描画にはWebGPU対応の最近のデスクトップブラウザー（例: ChromeまたはEdge）が必要。The WatchmakerはWebGL 2を使用する。Lint・整形コマンドにはnpm依存パッケージの導入が必要。

## 実行条件

- Node.js 22.15以降と、WebGPU対応の最近のデスクトップブラウザーが必要。リポジトリで `npm start` を実行して起動し、表示されたURLをブラウザーで開く。別ポートは `npm start -- 9000` のように指定できる。READMEによれば、シーンは高負荷で、Apple silicon搭載MacのChromeでは初回ロードに約15〜50秒、ブラウザーが2〜9 GBのメモリーを使い、16 GBが快適な目安。環境によって遅くなったりシーンを起動できなかったりする場合、ギャラリーは録画を再生する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.15以降を用意し、リポジトリのルートで `npm start` を実行して、表示されたURLをWebGPU対応ブラウザーで開く。Spaceで再生・一時停止、左右矢印で1フレーム送り、Vでフリーカメラ、[ と ] で前後のシーンに切り替えられる。

## 変更履歴

- 2027-01-02: 初回登録
