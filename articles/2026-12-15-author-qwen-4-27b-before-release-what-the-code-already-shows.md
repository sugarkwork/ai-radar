---
name: "Qwen 4 27B Before Release: What the Code Already Shows"
genre: "article"
url: "https://lowvramlab.com/notes/qwen-4-27b-before-release"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "サイトの About は掲載記事を例示用とし、完了した研究ではないと明記している。記事はQwen 4 27Bを実行しておらず、正式なモデル構成・公開予定・ライセンスは未確認。PR原本とアーカイブは今回取得できなかった。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2133427485098267019"]
fetched_at: "2026-12-25T07:47:57.285853+00:00"
---

# Qwen 4 27B Before Release: What the Code Already Shows

## テーマ

- Qwen 4 27Bについて、vLLM XPUのPR #22とtransformers・llama.cpp・SGLangのコードを手がかりに、Qwen 3.8 27Bとの構成差、量子化テスト、8GB VRAMでの推定を整理する。

## 著者の主張

- 著者はIntelのPRにFP8・INT4の実行記録とMTPの照合結果があると報告。カーネル形状から残差ストリームが4本と推定し、QSAの重みの有無は不明としている。8GB環境でのdense 27Bの速度は実測値と区別した概算。

## 裏取り・注意点

- transformersのQwen4文書、llama.cppの変換コード、SGLangのPR #55674へのリンクを確認した。PR #22の実行結果は記事が引用する報告であり、独立実測は未確認。20問の評価から最終モデルの性能順位は判断できない。記事の8GB速度推定はメモリ帯域を仮定した計算。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文、transformersのQwen4文書、llama.cppの変換コード、SGLang PR #55674、記事が参照するPR #22のアーカイブ、Lowvram LabsのAboutを参照。

## 変更履歴

- 2026-12-25: 初回登録
