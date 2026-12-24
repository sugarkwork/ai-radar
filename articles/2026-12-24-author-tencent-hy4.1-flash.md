---
name: "Tencent Hy4.1 Flash: 配布状況・ライセンス・推論環境を整理した記事"
genre: "model-serving"
url: "https://neuralbrew.ai/en/articles/2026/12/tencent-hy4-1-flash-open-weights-pricing-task-cost-maas-license/"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "記事に記載された配布状況、価格、ライセンス条件、ベンチマーク値および推論手順は、この記事の記述として収録。独立した再現・実用性確認は未確認で、記事中でも一部の性能主張はTencent自身の評価とされている。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2136104470924677438"]
fetched_at: "2026-12-24T21:58:24.987676+00:00"
---

# Tencent Hy4.1 Flash: 配布状況・ライセンス・推論環境を整理した記事

## テーマ

- Tencent Hy4.1 Flashの重み配布とライセンス、API価格、vLLM・SGLangでのサーバー推論環境をまとめた記事。

## 著者の主張

- 記事によると、BF16およびINT4の重みが公開され、vLLMとSGLang向けのDockerイメージと推論レシピが用意された。記事は推論設定例として tensor parallel size 8 を挙げ、reasoning_effort に high または no_think を指定できると説明している。記事はまた、Tencent Hy License 1.0のMaaS条項に該当する大規模ホストには別途書面ライセンスが必要と述べる。

## 裏取り・注意点

- この記事自体を、設定・配布状況・ライセンス条件を探すための知識資料として掲載する。記載内容は記事の説明であり、ここでは実機での起動や再現を確認していない。OSWorldの値など記事中の性能主張にはTencent自身の評価が含まれると記事が明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Neural Brew記事。記事内ではTencentのHugging Faceモデルカード、ライセンス、GitHubリポジトリ、公式発表などが出典として挙げられている。

## 変更履歴

- 2026-12-24: 初回登録
