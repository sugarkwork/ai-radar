---
name: "Universal Brain Model (Base)"
genre: "other"
url: "https://huggingface.co/facebook/universal-brain-base"
license: "cc-by-nc-4.0"
flags: ["unverified"]
risk_notes: "投稿の「装置ごとに全て1位」は公式論文の要約と表現が異なる。論文要旨は各装置で最高の総合スコアとする一方、73%の課題・装置ペアで上位3位としている。評価は著者らの報告で、独立実測ではない。Baseを含む現行公開チェックポイントは一部の事前学習研究のみで学習され、公式資料は母集団・装置・課題への一般化に限界があると説明。公式READMEではCPUで数分のチュートリアルはTinyモデルとして案内されているため、BaseのCPU実行性能は確認できていない。"
model: "facebook/universal-brain-base"
downloads: 111533
likes: 617
created: "2026-12-02"
updated: "2026-12-26"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/tetumemo/status/2130905389315371477"]
fetched_at: "2026-12-28T04:52:52Z"
---

# Universal Brain Model (Base)

## 出来ること

- EEG、MEG、頭蓋内EEG（iEEG）、fMRI、fNIRSの記録を対応する入力処理器とエンコーダで特徴表現に変換できる。公式モデルカードは分類・回帰・検索などの下流デコーダに使う想定を示している。

## 目的・背景

- 脳活動の記録装置ごとに分かれていたモデルを、5種類の記録方式に対応する単一の基盤モデルとして扱う研究。公式資料によると、事前学習では信号トークンの一部を隠して復元し、利用可能な場合は提示刺激の特徴も予測する。ベンチマーク性能やスケーリングの記述は論文著者らの報告。

## 収録ファイル

- Hugging Faceの対象リポジトリにはBaseチェックポイントが掲載されている。公式モデルカードはBaseのエンコーダを12層・幅768、85Mパラメータ（入力投影を含めると130M）と記載。重みはCC BY-NC 4.0。コードは別の公式GitHubリポジトリでMITライセンスとされる。

## 実行条件

- 公式READMEはPython 3.12以降を記載し、インストールでneuroai関連パッケージを導入、重みは初回利用時にHugging Face Hubから取得すると説明している。READMEのCPUで数分という案内はTinyモデルのチュートリアルについて。対象のBaseモデルでのCPU性能は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードの例では `pip install git+https://github.com/facebookresearch/universal-brain` の後、`load_processor` と `load_encoder` にモデルURIと `device="eeg"` を渡し、MNEの記録ファイルを8秒窓で処理してエンコードする。入力は事前学習時と同じ前処理が必要で、各装置のサンプリング周波数、フィルタ、スケーリング等はモデルカードのExpected inputs表に記載。

## 変更履歴

- 2026-12-28: 初回登録
