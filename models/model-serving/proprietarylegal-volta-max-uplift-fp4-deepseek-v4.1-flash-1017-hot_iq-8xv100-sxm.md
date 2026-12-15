---
name: "Volta Max uPLIft · DeepSeek-V4.1-Flash-1017 on 8× V100-SXM2"
genre: "model-serving"
url: "https://huggingface.co/ProprietaryLegal/Volta-Max-uPLIft-FP4-DeepSeek-V4.1-Flash-1017-hot_iq-8xV100-SXM2-PP2xTP4"
model: "ProprietaryLegal/Volta-Max-uPLIft-FP4-DeepSeek-V4.1-Flash-1017-hot_iq-8xV100-SXM2-PP2xTP4"
license: "mit"
downloads: 7050
likes: 2
created: "2026-11-10"
updated: "2026-11-13"
flags: ["unverified"]
risk_notes: "Hugging FaceモデルカードとAPIは今回取得できず、downloads・likes・作成日・更新日は入力に含まれる取得済みメタデータを採用。READMEによれば、fast prompt readingは品質未確立で、長文処理の障害履歴と特定の長文tool-loopで最終回答が出ないケースがある。ルーティング計画に使ったtallyは非公開。実用・再現性は独立確認していない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2121424131857981487"]
fetched_at: "2026-12-15T07:03:37+00:00"
---

# Volta Max uPLIft · DeepSeek-V4.1-Flash-1017 on 8× V100-SXM2

## 出来ること

- 作者のREADMEによると、DeepSeek-V4.1-Flash-1017を8枚のV100-SXM2 32GBで動かすvLLM系サービング構成。PP2×TP4で、ルーティング対象の専門家をカードメモリに置き、標準の2スロット設定では一部をNVFP4、残りをIQ2クラスの圧縮記録で扱う。vLLMのOpenAI互換APIとAnthropic Messagesエンドポイント、DeepSeekのtool-call/reasoning parser、DSparkによる投機的デコードを含む。fast prompt readingは品質が未確立とREADMEに記載。機能と効果は作者の説明。

## 目的・背景

- 作者は、FP4/FP8演算機能を持たず公式チェックポイント全体がカードメモリに収まらないV100環境向けに、低頻度の専門家を圧縮表現とし、よく使う専門家をNVFP4重みで扱う構成として説明。元のNVFP4専門家はMXFP4にビット単位で折り戻すと記載。READMEは第4リリースを2026-11-13時点の記録としている。

## 収録ファイル

- 投稿の対象はHugging Face上のモデルパッケージ。作者のREADMEは、サービング用ファイル、tier map、テンプレートを含むhot_iqパッケージを556 GBと記載し、コードリポジトリには重み、パック、コンパイル済みライブラリを含めないと説明。重みの内訳として、NVFP4専門家、ISTA-DASLab GSQ-RCO GGUF由来の他の専門家・非専門家テンソル・Engramテーブル、DeepSeek由来の設定・tokenizer・DSpark drafterを挙げている。

## 実行条件

- 作者のREADMEに記載された構成は8× V100-SXM2 32GB、PP2×TP4、NVLink。Python 3.12の専用venv、Volta sPLItを基礎とするSM70向けvLLM fork、およびソースからビルドするライブラリを使う。標準設定例はmax-model-len 524288、max-num-seqs 2、max-num-batched-tokens 8192。モデル単体の必要ホストRAMや対応OSは確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者のREADMEはRUNNING.mdで、エンジンとパッケージの準備・検査、実行ディレクトリ、オプション指定での起動、ログ確認、停止、ソースビルドの手順を案内。標準設定例にPP2×TP4、最大文脈長524288、2シーケンス、DeepSeek用parser、DSparkのdraft token数5を記載。設定に必要なloader keyが不足すると起動を拒否するとREADMEにある。実行はしていない。

## 変更履歴

- 2026-12-15: 初回登録
