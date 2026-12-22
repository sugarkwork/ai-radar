---
name: "Old photo restorers compared: which one keeps the real face? (ComfyUI)"
genre: "article"
url: "https://www.reddit.com/r/StableDiffusion/comments/1ynlv9o/old_photo_restorers_compared_which_one_keeps_the/"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "unverified。比較結果は作者の報告。実用性・再現性は未確認。顔の一致スコアの測定条件や統計的な一般性は十分に確認できない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/aiaicreate/status/2134101881089827157"]
fetched_at: "2026-12-22T15:00:04.209705+00:00"
---

# Old photo restorers compared: which one keeps the real face? (ComfyUI)

## テーマ

- JanRT11によるComfyUIの古写真復元モデル比較。現代の写真を人工的に劣化させ、復元結果を元の顔と照合する方法を紹介。作者はFibo 2.0 Dev用ワークフローと任意のIdeogram 4.6グループを公開先として案内している。

## 著者の主張

- 作者の報告では6モデルを比較し、顔の一致スコアはFibo 2.0が0.80、Ideogram 4.6が0.73、Qwen Image 2.1が0.65。損傷除去はQwenが最良と評価。Fibo Devでは50ステップから20ステップに減らし、約90秒で見た目が同程度だったという。1 MPより2 MPを推奨し、Enhancerは無効にして比較。先行アップスケールや二度目の処理は損傷や顔の年齢表現に悪影響があったと報告。

## 裏取り・注意点

- 記事本文で比較方法と設定の記述を確認。作者自身もスコアと目視評価が一致しない例や、衣服の色を誤推定した例を挙げている。実際の古写真の色や失われた顔の特徴を確定できるという根拠はない。処理時間は作者の環境での報告。モデルの商用利用条件は各配布元のライセンスを確認する必要がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [作者のReddit記事](https://www.reddit.com/r/StableDiffusion/comments/1ynlv9o/old_photo_restorers_compared_which_one_keeps_the/) · [作者が案内するワークフロー](https://github.com/JanRTstudio/comfyui-workflows/tree/main/2612-old-photo-restoration) · [作者の動画](https://youtu.be/7O7Zn1R1E6A)

## 変更履歴

- 2026-12-22: 初回登録
