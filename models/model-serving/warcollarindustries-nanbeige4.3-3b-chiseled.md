---
name: "Nanbeige4.3-3B-Chiseled"
genre: "model-serving"
url: "https://huggingface.co/WarCollarIndustries/Nanbeige4.3-3B-Chiseled"
model: "WarCollarIndustries/Nanbeige4.3-3B-Chiseled"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "unverified。実用性と再現性は未確認。評価値は配布者の報告であり、生成上限による失敗件数も減少している。上限の影響を除いた正答率の改善幅は確認できない。推論例の trust_remote_code は配布元のコードを読み込むため、実行前に内容の確認が必要。"
downloads: 401
likes: 13
created: "2026-12-17"
updated: "2026-12-17"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/rS_alonewolf/status/2133953685747388489"]
fetched_at: "2026-12-23T09:49:00+00:00"
---

# Nanbeige4.3-3B-Chiseled

## 出来ること

- Nanbeige4.3-3Bを追加学習したテキスト生成モデル。配布者は反復的な推論と不要な文章を抑え、生成トークン数を削減することを狙っている。FP16の2,691問の評価では正答数が2,224から2,295、平均生成トークン数が2,675.7から1,838.5になったと報告している。

## 目的・背景

- ループ型Transformerを採用する派生元のトークン消費を抑える目的で公開された。配布者の評価では生成上限による失敗が270件から131件に減少した。両モデルが正答した1,066問でも生成トークン数の減少を報告している。独立した測定結果は確認していない。

## 収録ファイル

- FP16のSafetensors形式の重み、チャットテンプレート、推論例をモデルカードで確認できる。配布者はSHA256SUMS.txtによる重みの整合性確認も案内している。

## 実行条件

- モデルカードにはvLLMとPythonのTransformersによる実行例がある。例ではfloat16を使用し、モデルのリモートコード読み込みを許可する。OS、最低GPUメモリ、依存ライブラリの固定バージョンはモデルカードの手順では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- vLLMの例では対象モデルIDを指定し、dtypeをfloat16、max-model-lenを32768、reasoning-parserをqwen3に設定する。Transformersの例ではAutoTokenizerとAutoModelForCausalLMで読み込み、apply_chat_templateで入力を整形してgenerateを呼び出す。推奨サンプリング設定はtemperature 0.6、top_p 0.95、top_k 20。

## 変更履歴

- 2026-12-23: 初回登録
