---
name: "Muse-Glimmer-1.5-30B CHiPS-Abliterated V2 GGUF"
genre: "other"
url: "https://huggingface.co/Kujirachan/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-V2-GGUF"
flags: ["unverified"]
risk_notes: "2026年12月29日のV3更新で、リポジトリ名とファイル名を変えずに全16ファイルの重みが変更された。投稿の評価値は旧V2の結果であり、現行ファイルの値とは区別が必要。旧V2の推論長0.991倍は限定したテストでの文字数中央値で、一般的なトークン消費の削減を意味しない。必要なRAM・VRAMの最低値と対応OSはモデルカードから確認できなかった。"
model: "Kujirachan/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-V2-GGUF"
downloads: 117377
likes: 164
created: "2026-12-27"
updated: "2026-12-29"
license: "apache-2.0"
type: "model"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/HeLi8866/status/2137885817456767246"]
fetched_at: "2026-12-29T23:44:34Z"
---

# Muse-Glimmer-1.5-30B CHiPS-Abliterated V2 GGUF

## 出来ること

- Muse-Glimmer-1.5-30Bを基に、拒否応答を減らす目的で重みを編集した文章生成用GGUFモデル。配布者のQ8_0評価では、旧V2は90件中75件に回答、明示的な拒否は0件だった。現行V3更新版は82件に回答、拒否0件と報告されている。この分類は回答の正確性や安全性を測るものではない。

## 目的・背景

- CHiPSによる編集を731個中36個の重みテンソルに適用したコミュニティ版で、MetaやUnslothの公式配布ではない。配布者の再評価では、旧V2の平均パープレキシティ変化は元モデル比+2.76%、V3は+2.66%。投稿の+2.93%は旧評価の値で、結果は量子化や評価条件に依存する。

## 収録ファイル

- 16種類のGGUFファイルを配布。ファイル容量の例は2ビットのUD-IQ2_XXSが10.7GB、4ビットのUD-IQ4_XSが15.7GB、Q8_0が29.6GB。画像入力用のmmprojと投機的デコード用のdflashは別途、元のUnsloth配布から取得する方式。ライセンスはApache-2.0。

## 実行条件

- 配布者はMuse-Glimmer対応を含むllama.cppのmasterからビルドしたllama-serverを使用。ファイル容量に加えて推論時のメモリが必要で、必要量は量子化、コンテキスト長、GPUへの配置などに依存する。配布者のQ8_0評価ではNVIDIA L4にCPUオフロードを併用した。

対応言語: 配布者は文章生成の評価に英語・日本語・中国語の入力を使用。対応範囲全体は不明。（出典: https://huggingface.co/Kujirachan/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-V2-GGUF）
日本語対応: 日本語の文章入出力について、配布者はV3 NVFP4での確認を報告している。品質や全量子化での動作を保証するものではない。（出典: https://huggingface.co/Kujirachan/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-V2-GGUF）

## 使い方

- 配布ページから希望の量子化ファイルを選び、対応するllama.cppで読み込む。モデルカードにはhf downloadでQ8_0を取得し、llama-serverの-mにファイルを指定して起動する例がある。旧V2を再現する場合はモデルカード記載のリビジョン7770c2847a664655aaca484bef8d66a23bdaf8deを指定する。

## 変更履歴

- 2026-12-29: 初回登録
