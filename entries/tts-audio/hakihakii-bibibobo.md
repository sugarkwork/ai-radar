---
name: "bibibobo"
genre: "tts-audio"
url: "https://github.com/hakihakii/bibibobo"
repo: "hakihakii/bibibobo"
license: "MIT"
stars: 186
language: "HTML"
created: "2026-11-15"
updated: "2027-01-01"
forks: 12
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 8
size_kb: 391
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文は日本語の仮名をスキップすると述べる一方、READMEは日本語の仮名を逐字発声すると記載している。 日本語の仮名は発声対象外とする投稿文の説明と、READMEの「日文假名逐字发声」は食い違う。READMEでは合成音は実際の発音を再現せず、音声から台詞の内容は聞き取れないとしている。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2130090228597817813"]
fetched_at: "2027-01-02T06:27:12.315484+00:00"
---

# bibibobo

## 出来ること

- 文字列から、文字ごとの短いキャラクター風効果音を合成し、16-bit・モノラルWAVに出力できる。READMEは、同じ文字列が毎回同じ音になること、句読点による音程変化、2種類の内蔵音声とカスタム音声パラメータを説明している。ブラウザー、Node.js、コマンドラインでの利用例がある。READMEの説明では実際の言葉の発音を再現せず、台詞の内容は聞き取れない。

## 目的・背景

- 録音素材や音声モデルを使わずに、ゲームやビジュアルノベルの逐字効果音、動画・アニメーションのキャラクター風効果音、デスクトップペットなどに使う用途をREADMEが挙げている。READMEは実装原理として、のこぎり波、2つのバンドパスフィルター、文字列ハッシュによる音程・口型選択を説明している。

## 依存関係

- READMEは依存関係なしと記載。ブラウザーでは `bibibobo.js` を直接利用でき、Node.jsのコマンドライン例では `node cli.mjs` を実行する。

## 実行条件

- README記載の利用形態はブラウザー、Node.js、コマンドライン。生成サンプルは44.1 kHz・モノラルで、WAV出力は16-bit・モノラル。必要なNode.jsのバージョンや対応OSはREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、リポジトリを取得して `node cli.mjs "今天吃白饭？" out.wav` を実行するとWAVを出力できる。JavaScriptでは `import {synth, toWav} from './bibibobo.js'` とし、`synth(text, opts)` のサンプルを `toWav(samples)` でWAVデータに変換する。

## 変更履歴

- 2027-01-02: 初回登録
