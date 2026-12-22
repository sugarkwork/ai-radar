---
name: "WebSfM: photogrammetry in a browser tab"
genre: "article"
url: "https://arxiv.org/abs/2612.31255v1"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/dansanburu/status/2135134618307403792"]
fetched_at: "2026-12-22T04:16:09.479956+00:00"
---

# WebSfM: photogrammetry in a browser tab

## テーマ

- 写真測量の処理をブラウザ内で実行し、点群、標高モデル、正射画像、テクスチャ付きメッシュなどを生成するWebSfMを紹介する著者論文。

## 著者の主張

- 論文では、Rust製カーネルをWebAssemblyとして動かし、Web Workerで並列処理し、対応環境ではWebGPUを使う構成を説明している。著者らの比較では、低テクスチャの屋内シーンの高密度点群でMetashapeを上回り、多くの開けた屋外シーンでは下回ったという。これらは論文著者による報告であり、独立した再現確認ではない。

## 裏取り・注意点

- 論文はarXivのプレプリント。記載された処理構成や評価結果は論文内の説明・著者報告として確認できるが、ここでは実機での動作や結果の再現性を独立に確認していない。掲載内容を実用に移す際の再現性も未確認。公式READMEでは、ブラウザ上での写真処理、WebGPUまたはCPU経路、機能ごとの実データ確認状況や制限が説明されている。READMEによるとUIは英語・ドイツ語で、SuperPoint重みには非商用研究のみの条件がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者論文（arXiv:2612.31255v1）。公式READMEも機能・ブラウザ条件・言語・利用制限との照合に参照。

## 変更履歴

- 2026-12-22: 初回登録
