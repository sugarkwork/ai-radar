---
name: "MiniMax-H3-ImageをRTX 4070 12GBで解像度別に生成した時間の記録"
genre: "image-gen"
url: "https://x.com/sep_is_heim/status/2120668479351325040"
published: "2026-11-14"
flags: ["unverified"]
risk_notes: "生成時間は投稿者の環境での計測。記事によると各条件は1回ずつで、初回読み込みの有無が混在している。独立した再計測ではない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/sep_is_heim/status/2120668479351325040"]
fetched_at: "2026-12-04T17:18:33.187047+00:00"
---

# MiniMax-H3-ImageをRTX 4070 12GBで解像度別に生成した時間の記録

## テーマ

- MiniMax-H3-Imageの出力解像度ごとの生成時間を、RTX 4070（VRAM 12GB）で比較した投稿と、その詳細条件を記した記事。

## 著者の主張

- 投稿者はBase 6stepで、約2MPが10.99秒、約4MPが15.02秒、約8MPが24.76秒、約16MPが55.67秒だったと報告している。詳細記事では、16MP（3072×5472）の生成もできたと述べている。これらは投稿者自身の環境での計測値。

## 裏取り・注意点

- 詳細記事には、RTX 4070 12GB、ComfyUI v0.45.0、拡散モデルW4A8、テキストエンコーダーNVFP4 AWQ、画像用VAE FP16、T2I・6ステップ・CFG 1・Euler/simpleという条件が記載されている。各解像度で3題材を生成し、記事は平均値と個別値を掲載。記事によると、各条件は1回ずつで初回読み込みの有無も混在している。比較条件をそろえた独立測定や、別環境での再現性は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 投稿者の詳細記事（条件、生成時間、計測上の注意、公開日）: https://note.com/sepiablue/n/n57ec96334a1b
投稿: https://x.com/sep_is_heim/status/2120668479351325040
公式 tela リポジトリ README（MiniMax-H3-Image VAEや対応条件の参考資料）: https://github.com/sfumato-ai/tela

## 変更履歴

- 2026-12-04: 初回登録
