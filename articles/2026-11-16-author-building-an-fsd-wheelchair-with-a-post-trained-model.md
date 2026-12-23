---
name: "Building an FSD wheelchair with a post-trained model"
genre: "article"
url: "https://ishaikh.com/blog/fsd-wheelchair"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "著者報告の評価は限定的な走行データに基づく。患者への提供や公道での安全性、汎用的な車椅子への適用は確認されていない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/tokufxug/status/2122870023173877767"]
fetched_at: "2026-12-23T09:46:15.145090+00:00"
---

# Building an FSD wheelchair with a post-trained model

## テーマ

- OmniVLA の追加学習と Gemini Robotics-ER 2 を用いた経路生成を、電動車椅子の試作機で検討した技術記事。スマートフォンの映像・ジャイロ・GPS、Arduino UNO Q、バックエンド、iPad を組み合わせた構成を紹介する。

## 著者の主張

- 著者らは単一フレームのモデルに記憶がない点を課題とし、経路を点列として出力させ、深度推定とジャイロを使う制御部分を分離したと報告している。走行ごとに画像・指令・実測位置を記録し、古いセンサー情報を含むデータを除外。OmniVLA の追加学習には LoRA、waypoint MSE、平滑化項、AdamW を使用したという。保持データでの最終 waypoint 誤差は元モデル 0.40 m、追加学習後 0.11 m と報告されている。

## 裏取り・注意点

- 記事には経路 JSON の例、学習設定、評価方法が掲載されている。数値は著者による測定であり、独立検証は未実施。保持データは各走行の中間部分から取っているため、未知の環境で同じ精度が得られるかは不明。実用・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Ibraheem Shaikh、Yaseen Moustafa、Adam Zeineldin、Urjit Chakraborty による記事。https://ishaikh.com/blog/fsd-wheelchair （2026-11-16 公開）

## 変更履歴

- 2026-12-23: 初回登録
