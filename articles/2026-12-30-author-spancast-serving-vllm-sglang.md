---
name: "spancast-serving: vLLM・SGLang向け投機的デコーディングプラグインの導入例とベンチマーク報告"
genre: "article"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1yx7cla/spancastserving_pipinstallable_zeropatch_vllm_and/"
published: "2026-12-30"
flags: ["unverified"]
risk_notes: "ベンチマーク値や対応範囲は投稿者の報告で、独立した再測定は未確認。記載されたGPU・モデル・ワークロード以外での効果や、実用上の再現性は未確認。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/twryunosuke/status/2138480841609376079"]
fetched_at: "2026-12-31T09:38:28.324361+00:00"
---

# spancast-serving: vLLM・SGLang向け投機的デコーディングプラグインの導入例とベンチマーク報告

## テーマ

- vLLMとSGLangで使う投機的デコーディング用プラグイン spancast-serving の導入例と、投稿者が報告する性能測定。

## 著者の主張

- 投稿者は、pipで導入でき、標準のvLLM・SGLangを改変せず利用できると説明。98.6Mパラメータのdrafterを使い、RTX 4090 48GB上で測ったスループットや、複数のモデル・ベンチマークでの速度向上を掲載している。これらは投稿者による報告であり、独立検証済みの結果ではない。

## 裏取り・注意点

- 投稿本文にはvLLMとSGLangそれぞれの導入・起動コマンド例がある。性能値はRTX 4090 48GB、BF16など投稿内に記された条件での投稿者報告。別の環境・モデル・タスクで同じ効果が得られるか、第三者による再現性は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Reddit投稿（投稿本文、導入例、ベンチマーク表）: https://www.reddit.com/r/LocalLLaMA/comments/1yx7cla/spancastserving_pipinstallable_zeropatch_vllm_and/

## 変更履歴

- 2026-12-31: 初回登録
