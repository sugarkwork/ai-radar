---
name: "Relic-Y2K-20B-Chat"
genre: "other"
url: "https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat"
model: "GeneralReasoning/Relic-Y2K-20B-Chat"
license: "apache-2.0"
downloads: 1697
likes: 313
created: "2026-12-17"
updated: "2026-12-17"
flags: ["unverified"]
risk_notes: "1999年以前のデータのみで事前学習したという説明と評価結果は配布者の報告で、独立には検証していない。利用可能な自然言語と日本語対応はモデルカードで確認できなかった。"
type: "model"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/crazyMLguy/status/2134771291349815497"]
fetched_at: "2026-12-20T23:24:33+00:00"
---

# Relic-Y2K-20B-Chat

## 出来ること

- 配布者は、1999年12月31日時点を知識の基準とする20Bの会話モデルと説明している。過去時点の情報を前提にした会話や予測を試せる。モデルカード掲載の評価は配布者独自の評価環境によるもので、同カードも一部の比較は公開値と直接比較できないとしている。

## 目的・背景

- 配布者によると、2000年以降を知らないモデルで過去時点からの予測や推定を試し、後から実際の結果と照合できるようにする目的。1999年以前に書かれたテキストで事前学習したという説明も配布者の報告である。

## 収録ファイル

- モデル重み、tokenizer等に加え、専用の `modeling_relic.py` と SGLang・vLLM用パッケージがあるとモデルカードに記載。ファイル一覧の全体や各ファイルの個別用途はここでは列挙しない。

## 実行条件

- 配布者はbfloat16、20Bの密なdecoder-only Transformer、コンテキスト長131,072 tokensと記載。通常のQwen3コードでは注意機構の構成が異なり誤った出力になるため、`trust_remote_code=True`で専用コードを使うか、同梱パッケージを使うよう案内している。Transformers例では `accelerate` が必要。ハードウェアの最低要件は確認できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードにはTransformersのPython例（`AutoTokenizer` / `AutoModelForCausalLM`、`trust_remote_code=True`、`device_map="auto"`）と、SGLangまたはvLLMでの配布手順が掲載されている。vLLM手順ではモデルをダウンロードして同梱の `vllm/` プラグインをインストールし、サーバーを起動する。詳細は一次資料を参照。

## 変更履歴

- 2026-12-20: 初回登録
