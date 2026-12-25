---
name: "H3 Image Edit vs Qwen Image 2.1 Edit"
genre: "image-gen"
url: "https://www.reddit.com/r/StableDiffusion/comments/1y0csoc/h3_image_edit_vs_qwen_image_21_edit/"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "カスタムノードの完全な構成と再現性は未確認。作者によると一部の自作ノードは他環境で同様に動かない可能性がある。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/aiaicreate/status/2123562200182964613"]
fetched_at: "2026-12-25T07:02:35.110124+00:00"
---

# H3 Image Edit vs Qwen Image 2.1 Edit

## テーマ

- MiniMax H3 Image Edit と Qwen Image 2.1 Edit によるローカル画像編集の比較。人物・動物・車両の置換を題材に、参照画像の特徴、構図、衣服、照明などを指定したプロンプトと生成例を紹介する。

## 著者の主張

- 作者 Producing_It は RTX 5090 と ComfyUI を使用し、ローカル LLM のノードでプロンプトを拡張したと述べている。原指示を基に、H3 では Picture と Subject、Qwen では image の参照表記を使った拡張例を掲載。犬への人物置換では H3 52.17秒、Qwen 153.71秒と報告している。ほかにアルバム表紙、スタジアム、雪上の車両の置換例がある。

## 裏取り・注意点

- 掲載本文で条件と各時間の記載を確認した。時間は作者の報告で、プロンプト拡張時間を含まない。作者によれば H3 の多くは48MPで生成後8MPに縮小し、Qwen は8MPで出力した。最初の H3 例には内部20MPとの個別記載がある。生成条件が異なるため、時間差を同一条件での速度差として扱えない。コメントには構図と参照対象の細部で評価が分かれる意見もある。独立実測は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Producing_It、r/StableDiffusion、2026-11-19。https://www.reddit.com/r/StableDiffusion/comments/1y0csoc/h3_image_edit_vs_qwen_image_21_edit/

## 変更履歴

- 2026-12-25: 初回登録
