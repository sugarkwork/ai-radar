---
name: "SceneAnything: Agentic Reconstruction of Large-Scale Mesh Scenes from a Single Video"
genre: "link-inspiration"
url: "https://arxiv.org/abs/2611.25340"
pricing: "unknown"
pricing_detail: "論文ページの閲覧料金や関連する実装の料金は明記を確認できず。"
signup_required: false
flags: ["unverified"]
risk_notes: "実装一式の公開時期・利用条件は確認できない。論文記載の評価結果は著者らの報告であり、独立実測ではない。"
type: "link"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/masahirochaen/status/2139002335561171358"]
fetched_at: "2027-01-02T05:27:57Z"
---

# SceneAnything: Agentic Reconstruction of Large-Scale Mesh Scenes from a Single Video

## 目的

- 単一の実写または生成動画から、編集可能なメッシュベースのBlenderシーンを構成するエージェント方式を説明する論文。動画生成と組み合わせたテキストからシーンを作る用途にも触れている。

## 何ができるか

- 論文によると、カメラ・深度・セグメンテーション推定を共有基盤として、シーン計画担当エージェントが各部の作成を依頼し、作者エージェントがパラメーター化したBlenderプログラムを書く。可視性と適合度に応じて構築詳細度を選び、見えない領域は補完して推定部分として記録する。NVIDIAの研究ページは、出力シーンに個別にラベル付けされたメッシュ、マテリアル、照明、対応する動きを含め、視点変更や再照明、オブジェクト編集ができると説明している。論文は100シーンで評価し、一部比較で元視点の一致度および新視点での内容類似度が比較対象を上回ったと報告する。これらは著者らの説明・評価結果であり、独立検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- arXiv論文ページの閲覧料金、および論文で説明する仕組みの利用料金は確認できない。

## 登録の要否

- 論文ページの閲覧に登録が必要との記載は確認できない。

## 変更履歴

- 2027-01-02: 初回登録
