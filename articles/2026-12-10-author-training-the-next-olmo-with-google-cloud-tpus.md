---
name: "Training the next Olmo with Google Cloud TPUs"
genre: "article"
url: "https://allenai.org/blog/google-cloud-neurips"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "記事は初期段階の報告。著者が記述した学習結果・評価であり、独立検証ではない。記事によればポストトレーニングは継続中で、能力比較と再現用リソースは今後公開予定。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131857901798998117"]
fetched_at: "2026-12-27T07:38:40.160369+00:00"
---

# Training the next Olmo with Google Cloud TPUs

## テーマ

- Google Cloud TPU上で次期Olmoを学習する共同研究の初期報告。Mixture-of-Experts構成、学習スタックの移植、専門家ルーティングの変更について説明している。

## 著者の主張

- Ai2は、72.6B総パラメータ・トークンあたり4.1B有効のMoEモデルを、Cloud TPU v4 3,072チップで14兆トークン、17.8日間学習したと報告。初期評価ではOlmo 3 32Bと同等以上で、学習計算量は約70%少なかったとしている。学習にはJAX、MaxText、Cloud Pathways、Pallas、GKEを使用。記事では、PyTorchベースのOlmo-coreとMaxTextで同一データを使って比較し、損失曲線と評価結果が一致したと説明する。また、文書全体を見て専門家プールを選ぶ方式が推論時との不一致を起こしたため、各トークン選択時点までに見たテキストだけでプールを決める方式へ変更したと記載している。

## 裏取り・注意点

- 公開日と研究内容はAi2自身の記事で確認。上記の数値、比較、学習挙動は記事の著者による報告で、独立した実測としては確認していない。記事公開時点ではポストトレーニングと強化学習が継続中で、詳細な能力比較、実行に必要な資源、再現用資料は後日公開予定とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Ai2, “Training the next Olmo with Google Cloud TPUs” — https://allenai.org/blog/google-cloud-neurips

## 変更履歴

- 2026-12-27: 初回登録
