---
name: "How we got Gemini back to the frontier"
genre: "eval"
url: "https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "比較値や評価結果はGoogleが記事内で述べる社内評価・テストの報告であり、独立検証ではない。評価手順や対象タスクなど、再現性の判断に必要な詳細は記事に示されていない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/TiagerBao/status/2135942666844278866"]
fetched_at: "2026-12-24T14:59:55.827072+00:00"
---

# How we got Gemini back to the frontier

## テーマ

- Gemini NeonとHeliumの事後学習、エージェントの評価・安全策、Google社内での利用とフィードバック。

## 著者の主張

- Google DeepMind VP Melvin Johnsonは、NeonがCarbon比でunder-serviceを43%、overreachを13%減らしたと説明する。Heliumは標準のthinking設定でHydrogenと同等の最高知能スコアを40%以上少ない出力トークンで達成し、社内コーディングテストでは開発者が編集をキャンセルまたは戻す頻度が40%低下したという。Neonが計画・調整し、Heliumが並列subagentとして調査、ファイル検索、範囲を限定した実装を処理する構成も説明している。安全性について、Neonのhonesty評価pass rateは99.2%で、コーディングタスクのshortcut率は2.45%、Heliumは1.2%（Hydrogenは3.2%）と報告。思考過程を罰したりmonitorに対抗して最適化したりしない方針にも触れている。これらは記事中のGoogle側の説明・報告値。

## 裏取り・注意点

- 公式記事本文で、投稿にあるNeon/Carbonの43%・13%、Heliumの40%以上のtoken削減、shortcut率1.2%対3.2%、編集のcancel/revert 40%減、Neonを計画役・Heliumを並列subagentにする構成を確認した。投稿の「誠実度99.2%」は記事ではhonesty evaluationのpass rateとして記載されている。評価値はGoogleの社内評価・テストに関する記事内の報告で、評価方法の詳細や独立した再測定は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Google公式記事「How we got Gemini back to the frontier」https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/

## 変更履歴

- 2026-12-24: 初回登録
