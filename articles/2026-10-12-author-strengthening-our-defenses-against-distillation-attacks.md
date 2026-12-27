---
name: "Strengthening our defenses against distillation attacks"
genre: "article"
url: "https://www.anthropic.com/news/distillation-defenses"
published: "2026-10-12"
flags: ["unverified"]
risk_notes: "効果の数値、検知・アカウント停止件数、誤検知率はいずれもAnthropicによる報告で、独立検証は確認できていない。同社は高度かつ継続的な回避試行への耐性をまだ確認しておらず、効果がどの程度続くかも不明としている。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TiagerBao/status/2124811842409415163"]
fetched_at: "2026-12-27T10:47:01.777427+00:00"
---

# Strengthening our defenses against distillation attacks

## テーマ

- AnthropicがClaudeへの蒸留目的の推論抽出を防ぐために導入した対策と、同社が報告する初期評価。

## 著者の主張

- Anthropicは、Claudeの推論を要約して提示する対策を評価し、完全な推論記録で学習したモデルのSWE-bench Verifiedスコアが80.4%、要約記録では71.8%だったと報告している。新しい対策として、会話・モデル・アカウント間での推論移動を制限する仕組み、推論抽出要求を検知する二段階分類器、反復試行への利用制限やアカウント停止を説明。分類器導入後、同社プラットフォーム上で蒸留者が抽出した推論トークンが導入前より10～100倍少なくなり、関連アカウントを数万件停止したとしている。これらはAnthropicによる説明・評価である。

## 裏取り・注意点

- 公式記事本文で手法、SWE-bench Verifiedの数値、抽出トークンの減少幅、アカウント停止件数を確認した。記事は、推論抽出トークンの推定を自社プラットフォーム上で行ったと説明し、高度かつ継続的な回避試行に対する実証はまだないとしている。独立した再現・実測は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Anthropic, “Strengthening our defenses against distillation attacks” — https://www.anthropic.com/news/distillation-defenses

## 変更履歴

- 2026-12-27: 初回登録
