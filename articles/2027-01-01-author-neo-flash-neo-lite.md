---
name: "Neo-FlashとNeo-Liteの公開、学習構成と層ループの解説"
genre: "article"
url: "https://chipdispatch.com/articles/neo-flash-brings-426b-open-weights-to-hugging-face-after-19-day-run"
published: "2027-01-01"
flags: ["unverified"]
risk_notes: "ベンチマーク値と学習効率の比較はArceeの報告に基づき、記事も独立したテストは報告されていないとしている。第三者による再現性は未確認。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2139365210217689349"]
fetched_at: "2027-01-02T15:45:43.809680+00:00"
---

# Neo-FlashとNeo-Liteの公開、学習構成と層ループの解説

## テーマ

- Arcee AIのNeo-Flash-BaseとNeo-Lite-Baseの公開内容、Neo-Flashの層ループ構造、学習条件と報告された評価結果をまとめた記事。

## 著者の主張

- 記事によると、Neo-Flash-Baseは総計426Bパラメーターで、最初と最後の各12層を1回通し、中間24層を共有重みで3回通す構成。記事は、指示チューニング前のベースモデルであり、チャットテンプレートではなくプレーンテキストで入力するようモデルカードが案内していると説明する。

## 裏取り・注意点

- 記事本文では重みの配布先としてHugging Faceを挙げ、両モデルのライセンスをOpenMDW-1.1としている。層ループの説明と利用上の案内は記事および記事が参照するArceeの資料についての記述であり、こちらでモデルを実行した確認ではない。ベンチマーク比較もArcee側の報告で、独立テストは記事に示されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Chip Dispatch, “Neo-Flash brings 426B open weights to Hugging Face after 19-day run” (2027-01-01). https://chipdispatch.com/articles/neo-flash-brings-426b-open-weights-to-hugging-face-after-19-day-run

## 変更履歴

- 2027-01-02: 初回登録
