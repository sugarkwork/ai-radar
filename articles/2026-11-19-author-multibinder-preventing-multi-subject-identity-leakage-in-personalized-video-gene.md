---
name: "MultiBinder: Preventing Multi-Subject Identity Leakage in Personalized Video Generation"
genre: "article"
url: "https://arxiv.org/html/2611.26164v1"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "論文の手法・評価結果は著者らの報告であり、独立した実機検証ではありません。公開実装や一般利用向けの手順は、この論文ページから確認できません。投稿にあるVACE-1.3Bとの88.3%、Phantom-1.3Bとの76.5%は、論文記載のユーザー調査条件におけるsubject consistencyの比較結果です。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2124540914362388810"]
fetched_at: "2026-12-27T04:07:05.388164+00:00"
---

# MultiBinder: Preventing Multi-Subject Identity Leakage in Personalized Video Generation

## テーマ

- 複数の参照画像を使うパーソナライズ動画生成で、人物や物体の外見・属性が別の被写体に混ざるidentity leakageを抑える研究手法。

## 著者の主張

- 論文は、動画拡散の前に参照画像ごとの視覚特徴を固有のentity phraseへ結び付けるCross-modal Entity Bindingと、MLLMがテキスト中の各被写体の行動・関係を解釈して条件特徴を作るNarrative-Aware Subject Arrangementの2段階を提案しています。著者らの30人による比較調査では、subject consistencyの勝率がVACE-1.3Bに対して88.3%、Phantom-1.3Bに対して76.5%と報告されています。いずれも論文内の評価設定・比較対象での著者報告です。

## 裏取り・注意点

- 論文本文で、2段階の構成、学習・評価の説明、比較調査の人数と勝率を確認しました。論文は手法の技術的説明を提供しますが、公開実装や一般利用者向けの再現手順はこの資料から確認できず、記載された効果の独立検証も行っていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料：arXiv論文HTML（公開日 2026-11-19）。https://arxiv.org/html/2611.26164v1

## 変更履歴

- 2026-12-27: 初回登録
