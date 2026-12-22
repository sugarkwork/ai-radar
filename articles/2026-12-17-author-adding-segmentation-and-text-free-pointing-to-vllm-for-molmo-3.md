---
name: "Adding segmentation and text-free pointing to vLLM for Molmo 3"
genre: "model-serving"
url: "https://huggingface.co/blog/allenai/molmo3-vllm"
published: "2026-12-17"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/yuanbaopower/status/2134426538804195498"]
fetched_at: "2026-12-21T14:51:31.116145+00:00"
---

# Adding segmentation and text-free pointing to vLLM for Molmo 3

## テーマ

- Molmo 3の注意機構による画像上の位置選択とセグメンテーションを、vLLM-Omniの推論パイプラインにプラグインとして組み込む実装解説。実用性・再現性は未確認。

## 著者の主張

- 著者はvLLMをforkせずに統合したと報告している。前処理で画像位置の対応表を保持し、画像埋め込みにViT特徴とメタデータを付加する。forwardで位置選択状態とマスクを管理し、compute_logitsで特殊トークンの順序を制御する。後処理で位置IDを画素座標に変換し、マスクを元画像サイズへ戻してランレングス符号化する。リクエストごとの状態管理にはvLLM-Omniを利用している。

## 裏取り・注意点

- 記事ではFULL_AND_PIECEWISEとFULLのコンパイル、Prefix Caching、流水線並列、投機的デコード、Beam Searchが非対応と明記されている。画像トークンの分割に関する問題を負荷試験で発見したという報告もある。これらは著者の報告であり、独立実測は行っていない。採用時は対象版の制約を確認する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Ai2著者記事 https://huggingface.co/blog/allenai/molmo3-vllm 。記事内のvLLM pluginリンクから実装を参照できる。

## 変更履歴

- 2026-12-22: 初回登録
