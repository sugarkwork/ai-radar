---
name: "生成AI研究室(185) Ideogram 4.6 Dev：構成・編集手順・ComfyUI設定"
genre: "article"
url: "https://make-profit.net/2026/12/12/genai-lab-185-ideogram-4-6-dev-open-weights-9-3b-single-stream-dit-34-layers-qwen3-vl-8b-text-encoder-flux2-vae-12-steps-no-cfg-up-to-4096x4096-multi-turn-editing-comfyui-0-48-int8-8-9gb-24gb-license/"
published: "2026-12-12"
flags: ["unverified"]
risk_notes: "記事は「int8のDiT 8.9GBとQwen3-VL-8B 8.7GBで24GB」と記載していますが、参照した公式モデルカードの配布形式一覧はbf16 38GB、fp8 21GB、nf4 14GBで、このint8構成の容量や24GBでの動作条件は確認できませんでした。記事自身も未検証としています。多段編集で変更箇所以外が保たれるという効果は公式の説明・著者の紹介であり、記事筆者による独立実測ではありません。重みの商用利用条件には年間売上の上限に加えて顧客・雇用主やホスト/API提供に関する条件があります。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2131550511904223721"]
fetched_at: "2026-12-27T13:58:04.607618+00:00"
---

# 生成AI研究室(185) Ideogram 4.6 Dev：構成・編集手順・ComfyUI設定

## テーマ

- Ideogram 4.6 Devのモデル構成と、テキストからの画像生成・参照画像を使った編集をComfyUIや公式推論コードで扱うための設定情報を紹介する記事。

## 著者の主張

- 著者は、9.3B・34層の単一ストリームDiT、Qwen3-VL-8B-Instruct、flux2-vae、12 step・CFGなし、最大4096×4096のモデルとして紹介しています。複数回の編集で変更箇所以外を保つことを特徴として挙げ、ComfyUI用ファイルの配置例や編集時のsnapback設定例も記載しています。著者自身は実機未検証と明記しています。

## 裏取り・注意点

- 公式Hugging Faceモデルカードは、34層の単一ストリーム構成、Qwen3-VL-8B-Instruct、12 step・CFGなし、最大4096×4096、参照画像を使った反復編集を説明しています。公式モデルカードの配布形式表はbf16 38GB、fp8 21GB、nf4 14GBで、記事記載のint8 8.9GB構成は確認できませんでした。公式資料は参照画像を使い、結果を次の編集の入力にする手順を案内しています。ComfyUI公式チェンジログにはIdeogram 4.6のノード対応が記載されていますが、記事のint8ファイル構成および24GBでの動作はその記載だけでは裏付けられません。重みはIdeogram 4.6 Non-Commercial Model Agreementで、年商100万米ドル未満の商用利用を認める条件が示されています。顧客・雇用主の売上条件やホスト/API提供には追加条件があります。性能効果や実用性は独立検証済みとして扱っていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と公開日: https://make-profit.net/2026/12/12/genai-lab-185-ideogram-4-6-dev-open-weights-9-3b-single-stream-dit-34-layers-qwen3-vl-8b-text-encoder-flux2-vae-12-steps-no-cfg-up-to-4096x4096-multi-turn-editing-comfyui-0-48-int8-8-9gb-24gb-license/
公式モデルカード・構成・配布形式・ライセンス・推論手順: https://huggingface.co/ideogram-ai/Ideogram-4.6-dev
公式ComfyUIチェンジログ: https://docs.comfy.org/changelog
公式モデル紹介: https://ideogram.ai/models/4.6-dev/

## 変更履歴

- 2026-12-27: 初回登録
