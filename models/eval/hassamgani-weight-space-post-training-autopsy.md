---
name: "Weight-Space Autopsy of Post-Training"
genre: "eval"
url: "https://huggingface.co/HassamGani/weight-space-post-training-autopsy"
model: "HassamGani/weight-space-post-training-autopsy"
license: "mit"
flags: ["unverified"]
risk_notes: "ベンチマーク結果と効果は作者が報告したもので、独立した再現確認はしていない。Hugging Faceの配布ページ本文は取得できず、同ページ上の個別ファイル構成・利用条件は確認できていない。"
downloads: 0
likes: 0
created: "2026-12-31"
updated: "2026-12-31"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2138932995666956343"]
fetched_at: "2027-01-02T02:26:29Z"
---

# Weight-Space Autopsy of Post-Training

## 出来ること

- 複数のLLMについて、追加学習前後の重み差分を低ランク分解などで解析する研究資料。READMEには評価スクリプト、ベンチマーク結果JSON、図、低ランク重み差分の配布が記載されている。

## 目的・背景

- 追加学習でモデルの重みがどう変化するかを調べ、abliteration、指示調整、推論蒸留の差を比較する。

## 収録ファイル

- GitHub READMEによると、解析スクリプト、結果JSON、図を収録。READMEはHugging Faceで重み差分を配布すると案内しているが、配布ページの個別ファイル一覧は今回確認できなかった。

## 実行条件

- READMEのQuickstartはrequirements.txtのインストールとPythonスクリプトの実行を記載し、例ではGPU評価用スクリプトにbatch-sizeを指定している。詳細なハードウェア要件は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- GitHub READMEのQuickstartにあるsuite指定を使って解析スクリプトを実行し、結果出力先を指定する。実行例はQwen2.5-14B指示調整、Llama-3.1-8Bのabliteration、およびDeepSeek-R1系評価を示す。

## 変更履歴

- 2027-01-02: 初回登録
