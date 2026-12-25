---
name: "Ling-3.1-flash-1019-singprobe"
genre: "eval"
url: "https://huggingface.co/inclusionAI/Ling-3.1-flash-1019-singprobe"
model: "inclusionAI/Ling-3.1-flash-1019-singprobe"
license: "mit"
flags: ["unverified"]
risk_notes: "投稿の追加負荷0.5%未満は技術報告の実装における著者報告であり、このチェックポイント単独の保証値としては確認できない。危険回答の自動遮断はモデルカードでは確認できず、リスクスコアを利用する側で処理を設計する必要がある。公式GitHub READMEの学習例はLing-3.0系で、1019版の学習手順としては扱わない。"
downloads: 989
likes: 5
created: "2026-11-19"
updated: "2026-11-26"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/NFT_Chen/status/2123386493624545677"]
fetched_at: "2026-12-25T02:27:52Z"
---

# Ling-3.1-flash-1019-singprobe

## 出来ること

- Ling-3.1-flash-1019の生成中の隠れ状態を利用し、トークンごとに入力意図、応答の危険性、幻覚リスクをスコア化する。8.13Mパラメータの注意機構プローブで、層23・47・71を参照する。作者の評価では応答安全性F1は0.8707、ストリーミング安全性の応答AUCは0.9844、トークンAUCは0.9411、幻覚検出AUCは0.8041。入力意図F1は比較対象の8Bモデルを下回る。

## 目的・背景

- 生成済みテキストを別の安全性モデルで再処理する方法に代わり、ベースモデルが生成時に計算した内部表現を監視に再利用する。技術報告では実装上の追加負荷を0.5%未満と報告している。評価結果は著者によるもので、実運用の検出率や誤検知率は入力分布と閾値に依存する。

## 収録ファイル

- model.safetensors、config.json、configuration_sing_probe.py、modeling_sing_probe.py、README.md。重みはBF16。ベースモデルは別途必要。公式学習コードは https://github.com/inclusionAI/SingProbe 。

## 実行条件

- 公式モデルカードの起動例はSGLangのtoken-probe対応ブランチ261029、対応wheel、ベースモデルとプローブのディレクトリ、H20 GPU 8基を前提とする。例ではtp=8、ep-size=8、context-length=16384を指定する。標準SGLangでの互換性や最小GPU構成は確認できない。例はtrust-remote-codeを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 対応するSGLangビルドを用意し、Ling-3.1-flash-1019を--model-path、プローブを--probe-ckptに指定してsglang.launch_serverを起動する。/generateの応答にあるmeta_info.token_probe_probsを読む。label_0〜label_7は入力意図、label_8は応答の危険性、label_9は幻覚リスク。公開時の後二者の較正済み閾値は0.5とされる。遮断処理の要否は利用側で判断する。

## 変更履歴

- 2026-12-25: 初回登録
